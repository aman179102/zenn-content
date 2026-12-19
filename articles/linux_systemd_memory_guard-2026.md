---
title: "1GB RAM VPSでPython常駐サービスを安定運用するsystemd設計"
emoji: "🐧"
type: "tech"
topics: ["linux", "systemd", "python", "devops", "vps"]
published: true
---

## 背景と課題
1GB の RAM を搭載した VPS で Python アプリケーションを常駐させる場合、メモリリークや突発的なメモリ消費がサービス停止の原因になります。  
また、systemd のデフォルト設定では `Restart=on-failure` しか指定されておらず、OOM（Out Of Memory）でプロセスが強制終了されても自動再起動が行われません。  
さらに、swap を有効にしても swap のスループットが低く、パフォーマンスが大幅に低下することがあります。  

## 解決アーキテクチャ
1. **systemd ユニットの MemoryMax を設定**  
   - メモリ上限を 900MiB に設定し、OOM を防止。  
2. **Restart=always を採用**  
   - 失敗時でも必ず再起動。  
3. **swap tuning**  
   - `vm.swappiness` を 10 に設定し、swap の使用頻度を抑える。  
4. **軽量な asyncio ワーカー**  
   - `asyncio` を使い、I/O 待ち時間を効率的に処理。  
5. **プロセス数の制御**  
   - `systemd` の `CPUQuota` で CPU 使用率を制限。  

## 実装コード

### 1. systemd ユニットファイル（`/etc/systemd/system/myapp.service`）
```ini
[Unit]
Description=My Python Asyncio Service
After=network.target

[Service]
# Python 実行ファイルへのパス
ExecStart=/usr/bin/python3 /opt/myapp/main.py
# 1GB RAM 以内に収める
MemoryMax=900M
# 失敗時に必ず再起動
Restart=always
RestartSec=5
# CPU 使用率を 80% に制限
CPUQuota=80%
# 環境変数
Environment=PYTHONUNBUFFERED=1
# 権限設定
User=myapp
Group=myapp

[Install]
WantedBy=multi-user.target
```

> **ポイント**  
> - `MemoryMax` はプロセスが指定サイズを超えると OOM で終了します。  
> - `Restart=always` により、OOM で終了しても自動で再起動します。  

### 2. Python アプリケーション（`/opt/myapp/main.py`）
```python
#!/usr/bin/env python3
import asyncio
import os
import logging

logging.basicConfig(level=logging.INFO,
                    format='[%(asctime)s] %(levelname)s %(message)s')

async def handle_request(request_id: int):
    """軽量な非同期タスク。"""
    logging.info(f"Start handling request {request_id}")
    # I/O 待ちをシミュレート
    await asyncio.sleep(1)
    logging.info(f"Finished request {request_id}")

async def main():
    """メインループ。"""
    request_id = 0
    while True:
        # 1 秒ごとに新しいタスクを生成
        asyncio.create_task(handle_request(request_id))
        request_id += 1
        await asyncio.sleep(1)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logging.info("Service stopped by user")
```

> **ポイント**  
> - `asyncio.create_task` でタスクを非同期に実行し、CPU をほとんど使わない設計。  
> - `MemoryMax` を超えないように、タスク数を制御するロジックを追加する場合は `asyncio.Semaphore` を利用すると便利です。  

### 3. swap tuning 用 Bash スクリプト（`/usr/local/bin/tune_swap.sh`）
```bash
#!/bin/bash
# swap tuning スクリプト
# 1. vm.swappiness を 10 に設定
sysctl -w vm.swappiness=10
# 2. swap のサイズを 512MiB に固定（必要に応じて変更）
swapon --discard -s 512M
echo "Swap tuned: swappiness=10, size=512MiB"
```
> **実行手順**  
> ```bash
> sudo chmod +x /usr/local/bin/tune_swap.sh
> sudo /usr/local/bin/tune_swap.sh
> ```

## ハマりやすい注意点
1. **MemoryMax の設定ミス**  
   - `MemoryMax` を 1GB 以上に設定すると、実際の RAM を超えて OOM が発生しやすい。  
   - 1GB の VPS では 900MiB くらいに抑えると安全です。  

2. **Restart=always の副作用**  
   - 無限再起動ループになる可能性があるため、`RestartSec` を適切に設定。  
   - `systemd-analyze` で再起動頻度を確認し、必要なら `Restart=on-failure` に戻す。  

3. **swap の過剰使用**  
   - `vm.swappiness` を 10 に設定しても、メモリ不足時は swap が頻繁に使用される。  
   - swap サイズは物理メモリの 1/2 以内に抑えると、ディスク I/O の遅延を最小限に。  

4. **Python の GC 設定**  
   - 大量のオブジェクト生成がある場合は `gc.set_threshold` で GC の頻度を調整。  
   - 例: `gc.set_threshold(700, 10, 10)` で頻繁に GC を走らせる。  

5. **systemd の CPUQuota**  
   - CPUQuota を設定しすぎるとタスクが遅延し、レスポンスが悪化。  
   - 実際の CPU 使用率を `top` で確認し、適切に調整。  

---

以上の設定を組み合わせることで、1GB RAM の VPS でも Python アプリケーションを安定して常駐運用できます。ぜひ試してみてください。

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
