---
title: "1GB RAM VPSでPython常駐サービスを安定運用するsystemd設計"
emoji: "🐧"
type: "tech"
topics: ["linux", "systemd", "python", "devops", "vps"]
published: true
---

## 背景と課題
1GB RAMのVPSは、データベースやメモリ集約型アプリケーションを動かすには足りないケースが多いです。  
しかし、Pythonで書かれた軽量なバックエンドサービス（例：非同期APIサーバー）を常駐させる場合、**systemd** を使って自動再起動やメモリ制限を設定することで、安定稼働を実現できます。  
主な課題は以下の通りです。

- **OOM killer** によるサービス停止
- **swap** の不適切な使用でI/O ボトルネック
- **systemd** の `Restart=` 設定を誤ると再起動ループ
- **asyncio** ワーカー数が多すぎるとメモリオーバー

## 解決アーキテクチャ
1. **systemd unit** で `MemoryMax=` を設定し、プロセスが使用できるメモリを制限。  
2. `Restart=always` と `RestartSec=` を組み合わせて、OOM発生時に自動再起動。  
3. swap のスワップアウトを抑えるために `vm.swappiness` を低めに設定。  
4. `asyncio` で動作するワーカーを **ThreadPoolExecutor** ではなく **ProcessPoolExecutor** ではなく、**asyncio** の `create_task` で軽量に管理。  
5. 必要に応じて `ulimit -n` でファイルディスクリプタ数を増やす。

## 実装コード

### 1. systemd unit ファイル (`/etc/systemd/system/myapp.service`)
```ini
[Unit]
Description=My asyncio Python service
After=network.target

[Service]
# Python interpreter path
ExecStart=/usr/bin/python3 /opt/myapp/app.py
# 1GB RAM を超えないように制限
MemoryMax=900M
# OOM killer で停止したら再起動
Restart=always
RestartSec=5s
# 低い swappiness で swap を抑制
# (systemd では直接設定できないため、systemd の ExecStartPre で設定)
ExecStartPre=/bin/sh -c 'sysctl -w vm.swappiness=10'
# ファイルディスクリプタ数を増やす
LimitNOFILE=65535

[Install]
WantedBy=multi-user.target
```

> **ポイント**  
> - `MemoryMax` は 900M に設定し、OS のカーネルが 1GB 近辺で OOM を起動しないようにします。  
> - `Restart=always` は **OOM** だけでなく、例外的な終了も再起動対象にします。  
> - `ExecStartPre` で `sysctl` を実行して `swappiness` を低く設定します。  

### 2. Python アプリ (`/opt/myapp/app.py`)
```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import asyncio
import os
import psutil  # psutil はメモリ使用量を監視するために使う

# 1. メモリ使用量を定期的にログに出力
async def monitor_memory():
    while True:
        mem = psutil.virtual_memory()
        print(f"[MEM] total={mem.total/1024**2:.0f}MB used={mem.used/1024**2:.0f}MB "
              f"percent={mem.percent}%")
        await asyncio.sleep(30)

# 2. 非同期タスクを作成
async def worker(id: int):
    # ここでは簡易的に CPU バウンドな計算を行う
    for _ in range(1000000):
        _ = _ * 2
    print(f"[WORKER {id}] 完了")

async def main():
    # 3. タスクを複数起動（メモリを考慮して 2 つに制限）
    tasks = [asyncio.create_task(worker(i)) for i in range(2)]
    # 4. メモリ監視タスクを同時に走らせる
    tasks.append(asyncio.create_task(monitor_memory()))
    await asyncio.gather(*tasks)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        print("Interrupted")
```

> **ポイント**  
> - `asyncio.create_task` で軽量にタスクを生成。  
> - `psutil` を使ってメモリ使用量を監視し、必要に応じてログを残す。  
> - CPU バウンドな処理は `worker` 内で行い、メモリ使用量はほぼ一定。  

### 3. swap tuning 用 Bash スクリプト (`/usr/local/bin/set_swappiness.sh`)
```bash
#!/bin/bash
# swap tuning スクリプト
# 1GB RAM の VPS では swap を極力抑える
sysctl -w vm.swappiness=5
echo "vm.swappiness set to 5"
```
このスクリプトを `systemd` の `ExecStartPre` で呼び出すか、`/etc/sysctl.d/99-myapp.conf` に設定を追加しても OK。

## ハマりやすい注意点
| 項目 | 注意点 | 回避策 |
|------|--------|--------|
| **MemoryMax** | 実際に使用するメモリが 900M を超えると OOM。 | `psutil.virtual_memory()` で実測値を確認し、必要なら 800M などに下げる。 |
| **Restart=always** | 無限再起動ループになるケース。 | `RestartSec=` を 10s 以上に設定し、`systemd` の `StartLimitBurst` を調整。 |
| **swap** | `vm.swappiness` を低く設定しすぎるとメモリ不足時に swap が使えず OOM。 | 5〜10 の範囲でテストし、必要なら 15 に上げる。 |
| **ファイルディスクリプタ** | 大量の接続を扱うと `LimitNOFILE` が不足。 | `LimitNOFILE=65535` などに設定し、`ulimit -n` も合わせる。 |
| **asyncio ワーカー数** | ワーカー数が多いとメモリが急増。 | `asyncio.Semaphore` で同時実行数を制限、または `concurrent.futures.ThreadPoolExecutor` を併用。 |
| **systemd の権限** | `ExecStartPre` で `sysctl` を実行するには root 権限が必要。 | unit ファイルに `User=root` を明示するか、`ExecStartPre` を `sudo` で実行。 |

---

以上の設定を組

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
