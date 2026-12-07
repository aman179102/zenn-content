---
title: "1GB RAM VPSでPythonサービスを安定運用するsystemd設計"
emoji: "🐧"
type: "tech"
topics: ["linux", "systemd", "python", "devops", "vps"]
published: true
---

## 背景と課題
1GB RAM の VPS で Python アプリケーションを常駐させる場合、メモリ不足が頻繁に発生します。  
- **OOM killer** が起動し、プロセスが強制終了される。  
- **swap** を利用しても I/O がボトルネックになり、レスポンスが遅くなる。  
- systemd のデフォルト設定では `Restart=always` が有効でも、再起動が連続して失敗するとサービスが停止してしまう。  

こうした状況を回避し、安定稼働を実現するために、systemd のユニット設定と Python 側の軽量設計を組み合わせることが重要です。

## 解決アーキテクチャ
1. **systemd ユニットのメモリ制限**  
   - `MemoryMax=` を設定し、プロセスが 512MiB を超えないように制御。  
   - `MemorySwapMax=` で swap の使用量も制限し、swap 過剰利用を防止。  

2. **再起動ポリシー**  
   - `Restart=always` と `RestartSec=5s` を組み合わせ、短時間での再起動を許可。  
   - `StartLimitBurst=` と `StartLimitIntervalSec=` を調整し、連続失敗時に自動停止を防止。  

3. **Python 側の軽量設計**  
   - `asyncio` ベースのワーカーを 4 つ程度に限定し、メモリフットプリントを抑える。  
   - `uvloop` を利用してイベントループを高速化。  

4. **swap tuning**  
   - `vm.swappiness` を 10 に設定し、メモリがほぼ満杯になった時のみ swap を使用。  
   - `vm.vfs_cache_pressure` を 50 に設定し、ディスクキャッシュの解放を抑制。  

## 実装コード

### 1. systemd ユニットファイル (`/etc/systemd/system/myapp.service`)
```ini
[Unit]
Description=My Python Asyncio Service
After=network.target

[Service]
# Python 実行ファイルへのパス
ExecStart=/usr/bin/python3 /opt/myapp/main.py
# 1GB VPS で 512MiB を上限に設定
MemoryMax=512M
# swap も 512MiB までに制限
MemorySwapMax=512M
# 常に再起動を許可
Restart=always
RestartSec=5s
# 連続失敗時の制御
StartLimitBurst=5
StartLimitIntervalSec=60

# 環境変数
Environment=PYTHONUNBUFFERED=1
Environment=LOG_LEVEL=info

[Install]
WantedBy=multi-user.target
```

> **ポイント**  
> - `MemoryMax` と `MemorySwapMax` を同じ値に設定することで、swap への依存を最小化。  
> - `RestartSec=5s` は再起動間隔を短くし、サービス停止時間を減らします。  

### 2. Python アプリケーション (`/opt/myapp/main.py`)
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import asyncio
import uvloop
import logging
import os

# uvloop をイベントループに設定
asyncio.set_event_loop_policy(uvloop.EventLoopPolicy())

logging.basicConfig(
    level=os.getenv("LOG_LEVEL", "INFO").upper(),
    format="%(asctime)s [%(levelname)s] %(message)s",
)

# 1 つのタスクを 4 つのワーカーで実行
NUM_WORKERS = 4

async def worker(worker_id: int):
    """軽量な asyncio ワーカー。"""
    while True:
        # ここに実際の処理を実装
        logging.info(f"Worker {worker_id} is processing...")
        await asyncio.sleep(2)  # I/O 待機をシミュレート

async def main():
    tasks = [asyncio.create_task(worker(i)) for i in range(NUM_WORKERS)]
    await asyncio.gather(*tasks)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logging.info("Shutting down gracefully.")
```

> **ポイント**  
> - `uvloop` を使用することで、標準 `asyncio` よりも高速にイベントループを動作させます。  
> - `NUM_WORKERS` を 4 に限定することで、メモリ使用量を 512MiB 以下に抑えられます。  

### 3. swap tuning 用 Bash スクリプト (`/usr/local/bin/tune_swap.sh`)
```bash
#!/bin/bash
# swap tuning スクリプト

# vm.swappiness を 10 に設定（メモリがほぼ満杯になるまで swap を使わない）
sysctl -w vm.swappiness=10

# vfs_cache_pressure を 50 に設定（ディスクキャッシュの解放を抑制）
sysctl -w vm.vfs_cache_pressure=50

echo "Swap tuning applied: swappiness=10, vfs_cache_pressure=50"
```

> **実行例**  
> ```bash
> sudo bash /usr/local/bin/tune_swap.sh
> ```

## ハマりやすい注意点
1. **MemoryMax の値が低すぎると OOM**  
   - アプリケーションが 512MiB を超える場合、systemd が即座に OOM で停止します。  
   - 必要に応じて `MemoryMax` を 600MiB などに増やすか、アプリ側でメモリ使用を更に削減してください。

2. **swap の過剰使用は I/O ボトルネック**  
   - `MemorySwapMax` を設定しても、swap が頻繁に使われるとレスポンスが低下します。  
   - `vm.swappiness` を低めに設定し、swap の使用を最小限に抑えることが重要です。

3. **Restart=always の連続失敗**  
   - `StartLimitBurst` と `StartLimitIntervalSec` を調整しないと、連続失敗時に systemd がサービスを停止します。  
   - 失敗原因をログで確認し、必要に応じて `RestartSec` を長くするなどの対策を行ってください。

4. **Python の GC 設定**  
   - 大量のオブジェクト生成がある場合、`gc` モジュールで自動 GC の頻度を調整するとメモリフットプリントが安定します。  
   - 例: `gc.set_threshold(700, 10, 10)` など。

5. **ログローテーション**  
   - `systemd-journald` のログが増えすぎるとディスク容量を圧迫します。  
   - `journald.conf` で `SystemMaxUse=` を設定し、ログサイズを制限してください。

---

この設計をベースに、1GB RAM の VPS でも Python アプリケーションを安定して稼働させることが可能です。  
必要に応じてメモリ制限や swap 設定を微調整し、実際の負荷に合わせて最適化してください。

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
