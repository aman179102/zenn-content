---
title: "1GB RAM VPSでPythonサービスを安定運用するsystemd設計"
emoji: "🐧"
type: "tech"
topics: ["linux", "systemd", "python", "devops", "vps"]
published: true
---

## 背景と課題
1GB RAM の VPS で Python を常駐サービスとして動かす場合、メモリリークや GC のタイミング、スワップの発生などが原因で頻繁にクラッシュやパフォーマンス低下が起きます。  
- **MemoryMax** を設定しないと、サービスがメモリを無制限に消費してしまう。  
- **Restart=always** を忘れると、クラッシュ時に手動で再起動しないとサービスが停止する。  
- スワップが有効だと、ディスク I/O が増え、応答が遅くなる。  
- asyncio ベースの軽量ワーカーを使っても、イベントループの設計ミスでメモリが増え続けるケースがある。

## 解決アーキテクチャ
1. **systemd unit**  
   - `MemoryMax` を 512MiB に設定し、サービスが 1GB を超えてメモリを消費しないようにする。  
   - `Restart=always` と `RestartSec=5s` で自動再起動を保証。  
   - `LimitNOFILE` を 65536 に設定し、ファイルディスクリプタ枯渇を防止。  

2. **swap tuning**  
   - `vm.swappiness=10` でスワップ使用率を低減。  
   - `tmpfs` を利用して一時ファイルをメモリ内に保持し、ディスク I/O を削減。  

3. **Python アプリ**  
   - `asyncio` を使った軽量ワーカーを 4 つ起動し、タスクキューを共有。  
   - `gc.set_threshold` を調整し、不要なオブジェクトの回収を早める。  

4. **監視**  
   - `systemd-analyze` で起動時間を確認。  
   - `journalctl -u myapp.service` でログをリアルタイム確認。  

## 実装コード

### 1. systemd unit ファイル (`/etc/systemd/system/myapp.service`)
```ini
[Unit]
Description=Asyncio Python Worker Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /opt/myapp/worker.py
WorkingDirectory=/opt/myapp
User=www-data
Group=www-data
# メモリ上限を 512MiB に設定
MemoryMax=512M
# ファイルディスクリプタ上限
LimitNOFILE=65536
# 自動再起動
Restart=always
RestartSec=5
# 環境変数
Environment=PYTHONUNBUFFERED=1

[Install]
WantedBy=multi-user.target
```
> **ポイント**  
> `MemoryMax` はバイト単位で指定でき、`512M` は 512MiB を意味します。  
> `Restart=always` により、Python が例外で終了しても 5 秒後に再起動します。

### 2. Python アプリ (`/opt/myapp/worker.py`)
```python
#!/usr/bin/env python3
import asyncio
import gc
import os
import random
import time

# GC の閾値を低めに設定（頻繁に回収）
gc.set_threshold(700, 10, 10)

# タスクキュー（シンプルなリスト）
queue = asyncio.Queue()

async def producer():
    """データをキューに投入する producer"""
    while True:
        await asyncio.sleep(random.uniform(0.1, 0.5))
        data = f"task-{int(time.time()*1000)}"
        await queue.put(data)
        print(f"[{time.strftime('%H:%M:%S')}] Produced: {data}")

async def worker(worker_id: int):
    """キューからタスクを取り出し処理する worker"""
    while True:
        data = await queue.get()
        # ここで実際の処理を行う（例: DB 書き込み）
        await asyncio.sleep(random.uniform(0.05, 0.2))  # 模擬処理時間
        print(f"[{time.strftime('%H:%M:%S')}] Worker {worker_id} processed: {data}")
        queue.task_done()

async def main():
    # 4 つの軽量ワーカーを起動
    workers = [asyncio.create_task(worker(i)) for i in range(4)]
    await producer()  # ここでは producer をメインタスクに
    await asyncio.gather(*workers)

if __name__ == "__main__":
    asyncio.run(main())
```
> **ポイント**  
> - `asyncio.Queue` を使うことで、複数ワーカー間で安全にタスクを共有。  
> - `gc.set_threshold` でガベージコレクションを頻繁に実行し、メモリリークを抑制。  
> - `asyncio.run` は Python 3.7 以降で推奨されるエントリポイント。

### 3. スワップと tmpfs 設定（Bash スクリプト）
```bash
#!/usr/bin/env bash
# swap tuning
sudo sysctl -w vm.swappiness=10
echo "vm.swappiness=10" | sudo tee -a /etc/sysctl.conf

# 1GB の tmpfs を /tmp にマウント（必要に応じて）
sudo mount -t tmpfs -o size=512M tmpfs /tmp
echo "tmpfs /tmp tmpfs defaults,size=512M 0 0" | sudo tee -a /etc/fstab
```
> **ポイント**  
> `vm.swappiness=10` はスワップ使用率を 10% に抑え、ディスク I/O を減らします。  
> `tmpfs` を 512MiB に設定することで、一時ファイルをメモリ内に保持し、スワップへの書き込みを防止します。

## ハマりやすい注意点
1. **MemoryMax の単位**  
   - `512M` は MiB、`512MB` は MB（10^6 バイト）です。誤って 512MB を指定すると 512MiB より 20% ほど大きくなり

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
