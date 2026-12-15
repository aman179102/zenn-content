---
title: "1GB RAM VPSでPythonサービスを安定運用するsystemd設計"
emoji: "🐧"
type: "tech"
topics: ["linux", "systemd", "python", "devops", "vps"]
published: true
---

## 背景と課題
1GB の RAM を持つ VPS で Python アプリケーションを常駐させる場合、メモリリークや GC のタイミング、外部サービスとの接続数などが原因で頻繁に Out‑of‑Memory (OOM) になることがあります。  
また、systemd のデフォルト設定ではプロセスがクラッシュした際に再起動が遅く、サービス停止時間が長くなることも課題です。  
さらに、swap が有効だと I/O ボトルネックが発生し、レスポンスが遅くなる恐れがあります。

## 解決アーキテクチャ
- **systemd の MemoryMax** を設定し、プロセスが許容メモリを超えたら自動で OOM で終了させる。  
- **Restart=always** と **RestartSec** を組み合わせ、クラッシュ時に即座に再起動。  
- **swap tuning**：swap を無効化し、物理メモリ不足時にページングが発生しないようにする。  
- **軽量 asyncio worker**：`asyncio` を使い、I/O を非同期で処理し、スレッド数を最小化。  
- **リソース監視**：`systemd` の `RuntimeMaxSec` と `CPUQuota` で長時間走行時のリソース使用を制限。  

## 実装コード

### 1. systemd ユニットファイル（`/etc/systemd/system/myapp.service`）
```ini
[Unit]
Description=MyAsyncPythonService
After=network.target

[Service]
# Python 実行ファイルとスクリプト
ExecStart=/usr/bin/python3 /opt/myapp/main.py
# 1GB を超えると OOM で終了
MemoryMax=1G
# 失敗時に即座に再起動
Restart=always
RestartSec=5s
# CPU 使用率を 50% に制限
CPUQuota=50%
# 10 分で自動停止し、再起動
RuntimeMaxSec=600
# 権限を制限
User=myapp
Group=myapp
# ログは journal に送る
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```
> **ポイント**  
> - `MemoryMax=1G` は物理メモリの上限を設定し、OOM を防止します。  
> - `Restart=always` と `RestartSec=5s` で 5 秒後に再起動。  
> - `CPUQuota=50%` は CPU を 50% に制限し、他サービスへの影響を抑えます。

### 2. Python アプリケーション（`/opt/myapp/main.py`）
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import asyncio
import aiohttp
import logging
import os

logging.basicConfig(level=logging.INFO,
                    format='[%(asctime)s] %(levelname)s %(message)s')

# 1. 非同期 HTTP クライアント
async def fetch(session, url):
    async with session.get(url, timeout=10) as resp:
        return await resp.text()

# 2. 定期タスク
async def periodic_task():
    async with aiohttp.ClientSession() as session:
        while True:
            try:
                data = await fetch(session, 'https://api.example.com/data')
                logging.info(f"Fetched data: {data[:50]}...")
            except Exception as e:
                logging.error(f"Error fetching: {e}")
            await asyncio.sleep(30)  # 30 秒ごとに実行

# 3. メイン
async def main():
    logging.info("Service started")
    # 1 つの worker で十分。必要に応じて Task を増やす
    await periodic_task()

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logging.info("Service stopped by user")
```
> **ポイント**  
> - `asyncio.run` でイベントループを起動。  
> - `aiohttp` を使い、I/O を非同期で処理。  
> - `asyncio.sleep` でタスク間の待機を実装。  
> - 1GB RAM で動作するよう、メモリ使用量を抑える設計。

### 3. swap 無効化スクリプト（`/usr/local/bin/disable-swap.sh`）
```bash
#!/usr/bin/env bash
# swap を無効化し、/etc/fstab から永続化する

# 既存の swap を即時無効化
swapoff -a

# fstab から swap エントリをコメントアウト
sed -i.bak '/^\s*[^#]*\s*swap\s*/s/^/#/' /etc/fstab

echo "Swap has been disabled. Reboot may be required for changes to take effect."
```
> **ポイント**  
> - 物理メモリが 1GB しかない環境では swap が I/O ボトルネックになるため、無効化が推奨。  
> - `sed` で `fstab` を編集し、再起動後も swap が有効にならないようにする。

## ハマりやすい注意点
1. **MemoryMax の設定ミス**  
   - `MemoryMax=1G` とした場合、実際に使用されるメモリが 1GB を超えると OOM。  
   - 余裕を持たせるなら `MemoryMax=900M` などに設定し、`systemd` の `OOMScoreAdjust` で優先度を調整する。

2. **Restart の無限ループ**  
   - `Restart=always` だけでは、短時間で連続してクラッシュした場合に再起動が続く。  
   - `StartLimitBurst` と `StartLimitIntervalSec` を設定し、一定回数以上失敗したら停止させる。

3. **swap の再有効化**  
   - `disable-swap.sh` を実行した後に `swapoff -a` を忘れると、swap が残っている。  
   - `systemctl daemon-reload` で unit ファイルを再読み込みした後、`systemctl restart myapp` でサービスを再起動。

4. **CPUQuota の設定ミス**  
   - `CPUQuota=50%` は 1 CPU コアに対して 50% を意味する。  
   - マルチコア環境で 100% を超える

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
