---
title: "FastAPI × asyncpg で高スループットAPIを構築する実践パターン"
emoji: "⚡"
type: "tech"
topics: ["python", "fastapi", "postgresql", "asyncio", "backend"]
published: true
---

## 背景と課題

FastAPI は非同期 I/O を標準でサポートしているため、Web API のスループットを大幅に向上させることができます。しかし、データベースアクセスを同期で行うとイベントループがブロックされ、リクエスト数が増えるとレスポンスが遅くなります。  
PostgreSQL への接続を `asyncpg` で行う場合でも、接続数を増やしすぎるとサーバーがオーバーロードし、逆にスループットが落ちることがあります。さらに、クエリのパースや実行計画の生成はコストが高く、同じクエリを頻繁に実行するとパフォーマンスに大きな影響を与えます。

そこで、以下の課題を解決する実践パターンを紹介します。

| 課題 | 具体例 |
|------|--------|
| **接続数の最適化** | 接続プールを利用し、必要な数だけ接続を確保 |
| **クエリキャッシュ** | `asyncpg` の prepared statement を活用 |
| **ライフサイクル管理** | FastAPI の `lifespan` イベントでプールを生成・破棄 |
| **イベントループのブロック回避** | 同期関数を呼ばず、`async` で全処理を実装 |

## 解決アーキテクチャ

### 1. Connection Pooling

`asyncpg.create_pool()` を使い、アプリケーション起動時にプールを作成します。  
`max_size` と `min_size` を適切に設定し、同時接続数を制御します。  
プールは FastAPI の `lifespan` イベントで生成し、シャットダウン時に `pool.close()` でクリーンアップします。

### 2. Statement Caching

`asyncpg` は `prepare()` を呼ぶことで prepared statement を作成できます。  
同じクエリを複数回実行する場合は、プール内にキャッシュされた statement を再利用すると、クエリパースのオーバーヘッドが削減されます。  
`pool.fetch()` では自動で statement をキャッシュしますが、明示的に `prepare()` を使うとさらに高速化できます。

### 3. Lifespan Context Management

FastAPI の `@app.on_event("startup")` / `@app.on_event("shutdown")` ではなく、`lifespan` コンテキストマネージャを使うことで、非同期初期化とクリーンアップを簡潔に実装できます。  
これにより、プール生成時に `await` が必要な処理も正しく実行できます。

### 4. イベントループのブロック回避

- **同期関数の呼び出しを避ける**：`asyncpg` は非同期 API を提供しているので、`await` で呼び出します。  
- **CPU 集約タスクは別スレッドへ**：`asyncio.to_thread()` を使い、CPU 集約処理を別スレッドで実行。  
- **バックグラウンドタスク**：`BackgroundTasks` を使い、レスポンス後に実行したい処理を非同期で行う。

## 実装コード

### 1. FastAPI + asyncpg のサンプル

```python
# main.py
from fastapi import FastAPI, Depends, HTTPException
from asyncpg import Pool
import asyncpg
from contextlib import asynccontextmanager

app = FastAPI()

# ---------- Lifespan ----------
@asynccontextmanager
async def lifespan(app: FastAPI):
    # 接続プールを作成
    app.state.pool: Pool = await asyncpg.create_pool(
        dsn="postgresql://user:pass@db:5432/mydb",
        min_size=5,
        max_size=20,
        command_timeout=60,
    )
    yield
    # プールをクローズ
    await app.state.pool.close()

app.router.lifespan_context = lifespan

# ---------- Dependency ----------
async def get_pool() -> Pool:
    return app.state.pool

# ---------- エンドポイント ----------
@app.get("/items/{item_id}")
async def read_item(item_id: int, pool: Pool = Depends(get_pool)):
    # prepared statement をキャッシュして実行
    stmt = await pool.prepare(
        "SELECT id, name, description FROM items WHERE id = $1"
    )
    row = await stmt.fetchrow(item_id)
    if not row:
        raise HTTPException(status_code=404, detail="Item not found")
    return dict(row)

# ---------- バックグラウンドタスク ----------
@app.post("/items")
async def create_item(name: str, description: str, pool: Pool = Depends(get_pool)):
    # 非同期で挿入
    await pool.execute(
        "INSERT INTO items(name, description) VALUES($1, $2)",
        name,
        description,
    )
    return {"message": "Item created"}
```

**ポイント**

- `lifespan` コンテキスト

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
