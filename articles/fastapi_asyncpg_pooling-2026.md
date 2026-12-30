---
title: "FastAPI × asyncpg で高スループットAPIを構築する実践パターン"
emoji: "⚡"
type: "tech"
topics: ["python", "fastapi", "postgresql", "asyncio", "backend"]
published: true
---

## 背景と課題

近年、Web API のスループットを最大化するために **FastAPI** と **asyncpg** を組み合わせるケースが増えています。  
しかし、実際に本番環境で数千リクエスト/秒を処理するには、以下のような課題が潜んでいます。

1. **Connection pooling** が不十分だと、データベースへの接続確立がボトルネックになる。  
2. **Statement caching** を行わないと、同じ SQL を毎回コンパイルしてしまい、CPU とメモリを無駄に消費する。  
3. **FastAPI の lifespan context** を適切に管理しないと、アプリケーション起動時にリソースが確保できず、リクエスト処理が遅延する。  
4. **event-loop blocking**（同期 I/O や長時間実行の CPU バウンド処理）が発生すると、他のリクエストが待機状態に陥る。

この記事では、上記課題を解決するための実践的なパターンを紹介します。  
実装例は Python で記述し、必要に応じて TypeScript（クライアント側）や Bash（環境構築）も併せて示します。

## 解決アーキテクチャ

### 1. Connection Pool の設定

`asyncpg.create_pool()` を使い、**最大接続数**と**接続待ちキュー**を適切に設定します。  
- `min_size` と `max_size` で同時に開く接続数を制御。  
- `max_inactive_connection_lifetime` でアイドル接続を自動クローズ。  
- `init` コールバックで `SET search_path` などの初期化を行う。

### 2. Statement Caching

`asyncpg` は内部で **prepared statement** をキャッシュしますが、明示的に `prepare()` を呼び出すことで再利用性を高めます。  
- `pool.acquire()` で取得した接続に対し、`conn.prepare(sql)` を実行。  
- 取得した `PreparedStatement` を **キャッシュ**（辞書）に保持し、再利用時に `execute()` で呼び出す。

### 3. FastAPI の Lifespan Context

FastAPI の `lifespan` を使い、アプリ起動時にプールを作成し、停止時にクリーンアップします。  
- `@app.on_event("startup")` で `asyncpg.create_pool()` を呼び出し、`app.state.pool` に保持。  
- `@app.on_event("shutdown")` で `pool.close()` を実行。  
- これにより、リクエストハンドラは `request.state.pool` から接続を取得できるようになる。

### 4. Event-loop Blocking を回避

- **同期 I/O**（ファイル読み込み、外部 API 呼び出し）は `asyncio.to_thread()` で非同期化。  
- **CPU バウンド**（画像処理、暗号化）は `ProcessPoolExecutor` を利用。  
- さらに、`asyncio.create_task()` でバックグラウンド処理を分離し、リクエストレスポンスを速く返す。

## 実装コード

### 1. FastAPI + asyncpg アプリケーション

```python
# main.py
import os
import asyncio
from typing import Dict

import asyncpg
from fastapi import FastAPI, Request, HTTPException

app = FastAPI()

# ---------- Lifespan ----------
@app.on_event("startup")
async def startup():
    # 環境変数から DB 接続情報を取得
    db_url = os.getenv("DATABASE_URL", "postgresql://user:pass@localhost:5432/dbname")
    # Connection pool の作成
    app.state.pool = await asyncpg.create_pool(
        dsn=db_url,
        min_size=10,
        max_size=50,
        max_inactive_connection_lifetime=300,  # 5 分でアイドル接続をクローズ
        init=init_connection,  # 接続初期化
    )
    # Statement cache を初期化
    app.state.prepared_statements: Dict[str, asyncpg.PreparedStatement] = {}

async def init_connection(conn: asyncpg.Connection):
    # 例: スキーマを設定
    await conn.execute("SET search_path TO public;")

@app.on_event("shutdown")
async def shutdown():
    await app.state.pool.close()

# ---------- Helper ----------
async def get_prepared(name: str, sql: str) -> asyncpg.PreparedStatement:
    """
    PreparedStatement をキャッシュし、再利用する。
    """
    cache = app.state.prepared_statements
    if name not in cache:
        async with app.state.pool.acquire() as conn:
            cache[name] = await conn.prepare(sql)
    return cache[name]

# ---------- API ----------
@app.get("/users/{user_id}")
async def get_user(request: Request, user_id: int):
    """
    ユーザー情報を取得するエンドポイント。
    """
    sql = "SELECT id, name, email FROM users WHERE id = $1;"
    stmt = await get_prepared("get_user_by_id", sql)
    row = await stmt.fetchrow(user_id)
    if not row:
        raise HTTPException(status_code=404, detail="User not found")
    return {"id": row["id"], "name": row["name"], "email": row["email"]}

# ---------- Background Task ----------
@app.post("/process")
async def process_data(request: Request, payload: dict):
    """
    CPU バウンド処理をバックグラウンドで実行。
    """
    loop = asyncio.get_running_loop()
    result = await loop.run_in_executor(None, heavy_computation, payload)
    return {"status": "completed", "result": result}

def heavy_computation(data: dict) -> dict:
    # 例: 大量データの集計
    total = sum(v for v in data.values() if isinstance(v, int))
    return {"total": total}
```

#### ポイント解説

- **Connection Pool**：`min_size=10` で最低 10 接続を確保し、`max_size=50` で同時接続上限を設定。  
- **Statement Cache**：`get_prepared()` で `PreparedStatement` をキャッシュ。  
- **Lifespan**：`startup` / `shutdown` でリソースを確保・解放

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
