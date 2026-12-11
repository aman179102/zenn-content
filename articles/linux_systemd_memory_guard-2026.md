---
title: "1GB RAM VPSでPythonサービスを安定運用するsystemd設計"
emoji: "🐧"
type: "tech"
topics: ["linux", "systemd", "python", "devops", "vps"]
published: true
---

## 背景と課題  
1GB の RAM を持つ VPS で Python の常駐サービスを動かす場合、メモリリークや突発的なメモリ消費がサービス停止の原因になりやすいです。  
- **メモリ不足**: Python の GC が遅延すると、メモリ使用量が急増。  
- **再起動ポリシー**: `systemd` のデフォルト設定だと再起動が無制限に行われ、リソースを浪費。  
- **スワップ**: スワップを有効にするとディスク I/O が増え、レスポンスが遅くなる。  

これらを踏まえ、1GB RAM でも安定して稼働できる設計を紹介します。

## 解決アーキテクチャ  
1. **systemd の MemoryMax と Restart=always**  
   - `MemoryMax` でサービスが使用できる最大メモリを制限。  
   - `Restart=always` でクラッシュ時に自動再起動。  
2. **swap のチューニング**  
   - `vm.swappiness` を 10 くらいに設定し、スワップ使用を抑制。  
3. **軽量な asyncio ワーカー**  
   - `asyncio` を使い、I/O 待ち時間を非同期で処理。  
   - `uvloop` を導入するとさらに高速化。  
4. **プロセス数の制御**  
   - `systemd` の `CPUQuota=` と `MemoryLimit=` でリソースを細かく管理。  

## 実装コード  

### 1. systemd ユニットファイル（`/etc/systemd/system/python-worker.service`）  
```ini
[Unit]
Description=Python Asyncio Worker
After=network.target

[Service]
# 実行ユーザー
User=pythonuser
# 実行ディレクトリ
WorkingDirectory=/home/pythonuser/app
# スクリプト実行
ExecStart=/usr/bin/python3 main.py
# メモリ上限（1GB から 200MB を引いた値）
MemoryMax=800M
# CPU 使用率上限（80%）
CPUQuota=80%
# 再起動ポリシー
Restart=always
RestartSec=5
# ログ設定
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```
> **ポイント**  
> - `MemoryMax` を 800M に設定し、Python が 200M までしか消費しないように制限。  
> - `Restart=always` でクラッシュ時に 5 秒後に再起動。  

### 2. Python スクリプト（`main.py`）  
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import asyncio
import logging
import os
import psutil  # psutil はメモリ使用量を確認するために使用

logging.basicConfig(level=logging.INFO,
                    format='%(asctime)s [%(levelname)s] %(message)s')

async def async_worker(task_id: int):
    """軽量な非同期タスク。"""
    logging.info(f"Task {task_id} started.")
    # I/O 待ちをシミュレート
    await asyncio.sleep(1)
    logging.info(f"Task {task_id} finished.")

async def monitor_memory():
    """定期的にメモリ使用量をログに出力。"""
    process = psutil.Process(os.getpid())
    while True:
        mem = process.memory_info().rss / (1024 * 1024)  # MB
        logging.info(f"Current memory usage: {mem:.2f} MB")
        await asyncio.sleep(10)

async def main():
    # 10 個の軽量タスクを並列実行
    tasks = [asyncio.create_task(async_worker(i)) for i in range(10)]
    # メモリ監視タスクを同時に走らせる
    tasks.append(asyncio.create_task(monitor_memory()))
    await asyncio.gather(*tasks)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logging.info("Shutting down.")
```
> **ポイント**  
> - `asyncio` で I/O 待ちを非同期に処理し、CPU をほぼアイドル状態に保つ。  
> - `psutil` でメモリ使用量をモニタリングし、`MemoryMax` を超えないように確認。  

### 3. swap 設定（`/etc/sysctl.d/99-swap.conf`）  
```bash
# スワップの使用率を抑制
vm.swappiness=10
# 低速スワップを無効化（必要に応じて）
vm.vfs_cache_pressure=50
```
> `sysctl -p /etc/sysctl.d/99-swap.conf` で即時反映。  

## ハマりやすい注意点  
1. **MemoryMax の設定ミス**  
   - `MemoryMax` を大きすぎると `systemd` が再起動を止めずに無限ループになる。  
   - 逆に小さすぎると正常に動作しない。実際のメモリ使用量を `psutil` で確認しながら調整。  

2. **Restart=always の誤用**  
   - 無限再起動はログファイルを膨らませる原因になる。  
   - `RestartSec` を適切に設定し、再起動間隔を確保。  

3. **スワップの無効化は慎重に**  
   - スワップを完全に無効にすると、メモリが枯渇した際にプロセスが OOM で強制終了。  
   - `vm.swappiness` を低めに設定し、必要に応じてスワップ領域を確保。  

4. **非同期タスクの数**  
   - タスク数が多すぎるとイベントループがオーバーヘッドを増やす。  
   - `asyncio.Semaphore` で同時実行数を制限すると安定性が向上。  

5. **ログの管理**  
   - `StandardOutput=journal` で journalctl に出力されるが、ログローテーションを忘れずに。  
   - `systemd` の `StandardError=journal` でエラーも同様に記録。  

---

以上の設計と実装を踏まえれば、1GB RAM の VPS でも Python の常駐サービスを安定して稼働させることが可能です。ぜひ試してみてください。

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
