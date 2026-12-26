---
title: "FastAPI × asyncpg で高スループットAPIを実現する実践パターン"
emoji: "⚡"
type: "tech"
topics: ["python", "fastapi", "postgresql", "asyncio", "backend"]
published: true
---

## 背景と課題
FastAPI は非同期 I/O を標準でサポートしており、Python で高速な REST API を構築する際に人気があります。  
しかし、データベースアクセスがボトルネックになるケースが多く、特に **PostgreSQL** を扱う場合は `asyncpg` を併用することで大きく性能が向上します。  
実際に運用する際に直面しやすい課題は次のとおりです。

| 課題 | 影響 |
|------|------|
| コネクションプールの設定ミス | 接続数不足でリクエストがタイムアウト |
| ステートメントキャッシュの未活用 | 1回目のクエリ実行時にパースコストが発生 |
| ライフサイクル管理の不備 | アプリ起動時にプール作成が遅延、終了時に接続が残る |
| イベントループをブロックする処理 | CPU 集中型タスクでレスポンスが遅延 |

この記事では、上記課題を解決しつつ **高スループット** を実現するための実践パターンを紹介します。

## 解決アーキテクチャ
1. **Connection Pooling**  
   `asyncpg.create_pool()` で `min_size` と `max_size` を適切に設定し、リクエストごとに接続を確立・破棄しないようにします。  
2. **Statement Caching**  
   `asyncpg` は内部でステートメントキャッシュを持っていますが、明示的に `prepare()` して再利用することでキャッシュヒット率を高めます。  
3. **Lifespan Context Management**  
   FastAPI の `lifespan` イベントを利用して、アプリ起動時にプールを作成し、終了時にクリーンアップします。  
4. **Event‑Loop Blocking の回避**  
   CPU 集中型処理は `asyncio.to_thread()` で別スレッドにオフロードし、イベントループをブロックしないようにします。

## 実装コード

### 1. FastAPI + asyncpg アプリ（Python）

```python
# main.py
from fastapi import FastAPI, Depends, HTTPException
from asyncpg import Pool, Connection
from asyncpg.pool import Pool as AsyncpgPool
import asyncio
from typing import List

app = FastAPI()

# ---------- Lifespan ----------
@app.on_event("startup")
async def startup():
    """
    アプリ起動時に asyncpg のコネクションプールを作成。
    min_size: 10 で即時応答を確保
    max_size: 50 で同時接続数を制限
    statement_cache_size: 100 でキャッシュヒット率を向上
    """
    app.state.pool: AsyncpgPool = await asyncpg.create_pool(
        dsn="postgresql://user:password@localhost:5432/dbname",
        min_size=10,
        max_size=50,
        statement_cache_size=100,
        init=init_pool,  # プール初期化時にステートメントをプリペア
    )

@app.on_event("shutdown")
async def shutdown():
    """
    アプリ終了時にプールをクローズしてリソースを解放。
    """
    await app.state.pool.close()


# ---------- Pool 初期化 ----------
async def init_pool(conn: Connection):
    """
    プールに入る

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
