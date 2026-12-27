---
title: "1GB RAM VPSでPythonサービスを安定運用するsystemd設計"
emoji: "🐧"
type: "tech"
topics: ["linux", "systemd", "python", "devops", "vps"]
published: true
---

## 背景と課題
1GB の RAM を持つ VPS で Python アプリケーションを常駐させる場合、メモリリークや予期せぬクラッシュが発生すると、サービス全体が停止してしまいます。  
また、swap を利用するとディスク I/O が増え、レスポンスが遅くなる恐れがあります。  
そのため、**systemd** のリソース制限と自動再起動機能、swap の最適化、そして軽量な `asyncio` ワーカー設計を組み合わせることで、安定稼働を実現します。

## 解決アーキテクチャ
1. **systemd unit**  
   - `MemoryMax` でプロセスのメモリ上限を設定  
   - `Restart=always` でクラッシュ時に自動再起動  
   - `StartLimitBurst` と `StartLimitIntervalSec` で再起動頻度を抑制  
2. **swap tuning**  
   - `vm.swappiness` を低めに設定し、RAM が不足したときのみ swap を利用  
   - `zram` を有効化して圧縮 swap を導入  
3. **Python アプリケーション**  
   - `asyncio` を使った非同期 I/O  
   - `uvloop` を利用してイベントループを高速化  
   - `asyncio.Semaphore` で同時実行数を制限し、メモリ消費を抑制  

## 実装コード

### 1. systemd unit ファイル (`/etc/systemd/system/async_worker.service`)
```ini
[Unit]
Description=Asyncio Worker Service
After=network.target

[Service]
# Python 実行ファイルへのフルパス
ExecStart=/usr/bin/python3 /opt/async_worker/main.py
# 1GB RAM を超えないようにメモリ上限を設定
MemoryMax=512M
# 失敗時に自動再起動
Restart=always
# 再起動頻度を制御（5回/10分）
StartLimitBurst=5
StartLimitIntervalSec=600
# 環境変数を設定
Environment=PYTHONUNBUFFERED=1
# ログは systemd-journald に送る
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```
> **ポイント**  
> - `MemoryMax` はアプリケーションが 512 MB を超えると OOM で停止します。  
> - `Restart=always` により、クラッシュ後に自動で再起動します。  
> - `StartLimitBurst` と `StartLimitIntervalSec` を設定して、短時間に連続再起動を防止します。

### 2. Python アプリケーション (`/opt/async_worker/main.py`)
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import asyncio
import logging
import uvloop  # 高速イベントループ
from aiohttp import ClientSession

# uvloop をデフォルトに設定
asyncio.set_event_loop_policy(uvloop.EventLoopPolicy())

# ログ設定
logging.basicConfig(level=logging.INFO,
                    format='[%(asctime)s] %(levelname)s: %(message)s')

# 同時実行数を制限するセマフォ（最大10タスク）
semaphore = asyncio.Semaphore(10)

async def fetch(session: ClientSession, url: str) -> str:
    """非同期で URL を取得する関数"""
    async with semaphore:  # メモリ消費を抑える
        async with session.get(url, timeout=10) as resp:
            resp.raise_for_status()
            return await resp.text()

async def worker(task_id: int, url: str):
    """1タスクの処理本体"""
    async with ClientSession() as session:
        try:
            content = await fetch(session, url)
            logging.info(f"Task {task_id}: fetched {len(content)} bytes")
        except Exception as e:
            logging.error(f"Task {task_id}: error {e}")

async def main():
    urls = [
        "https://example.com",
        "https://httpbin.org/get",
        # ここに実際に取得したい URL を追加
    ]
    tasks = [asyncio.create_task(worker(i, url)) for i, url in enumerate(urls, 1)]
    await asyncio.gather(*tasks)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logging.info("Interrupted by user")
```
> **ポイント**  
> - `uvloop` を使うことで、標準の `asyncio` よりも高速に I/O を処理できます。  
> - `asyncio.Semaphore` で同時に実行するタスク数を制限し、メモリ使用量を安定化。  
> - `ClientSession` をタスクごとに作成し、接続プールを効率的に利用します。

### 3. swap tuning 用 Bash スクリプト (`/usr/local/bin/tune_swap.sh`)
```bash
#!/usr/bin/env bash
# swap tuning スクリプト
# 1GB RAM の VPS で swap を最適化

# 1. vm.swappiness を 10 に設定（低い値で RAM が足りないときのみ swap を使用）
sysctl -w vm.swappiness=10

# 2. zram を有効化（圧縮 swap）
modprobe zram num_devices=1
echo lz4 > /sys/block/zram0/comp_algorithm
echo 512M > /sys/block/zram0/disksize
mkswap /dev/zram0
swapon /dev/zram0

# 3. swap の優先度を低く設定（必要に応じて）
echo "swap 0 0 10" >> /etc/fstab

echo "Swap tuning completed."
```
> **ポイント**  
> - `vm.swappiness=10` により、RAM がほぼ満杯になるまで swap を使わないようにします。  
> - `zram` はメモリ内に圧縮された swap を作成し、ディスク I/O を大幅に削減。  
> - `swapon` で zram を有効化し、`/etc/fstab` に記載して再起動時に自動マウントします。

## ハマりやすい注意点
| 項目 | 注意点 | 回避策 |
|------|--------|--------|
| **MemoryMax の設定** | 実際に必要なメモリより低く設定すると OOM で頻繁に停止。 | `ps -o rss= -p <pid>` で実測値を確認し、余裕を持たせる。 |
| **Restart=always** | 再起動が連続すると `StartLimitBurst` が上限に達し、サービスが停止。 | `StartLimitBurst` と `StartLimitIntervalSec` を適切に設定。 |
| **zram のサイズ** | サイズを大きくしすぎると RAM が圧迫される。 | `free -m` で残余 RAM を確認し、zram のサイズは `RAM/2` 以内に抑える。 |
| **async

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
