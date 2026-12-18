---
title: "FastAPI と asyncpg で実現する高スループットAPI構築パターン"
emoji: "⚡"
type: "tech"
topics: ["python", "fastapi", "postgresql", "asyncio", "backend"]
published: true
---

## 背景と課題

FastAPI は ASGI ベースで非同期 I/O をフル活用できるフレームワークですが、実際に高スループットを達成するにはデータベース接続管理が鍵となります。  
- **Connection pooling** が無いと、リクエストごとに新規接続を確立し、TCP ハンドシェイクや TLS のオーバーヘッドが増大します。  
- **Statement caching** を行わないと、同じクエリを毎回コンパイルするため CPU とメモリの負荷が増えます。  
- **lifespan context** を正しく扱わないと、アプリケーション起動時にリソースを確保できず、リクエスト処理が遅延します。  
- **イベントループをブロック** する処理（例：`time.sleep()` や CPU 集約型処理）をそのまま実装すると、他のリクエストが待たされてスループットが低下します。

本記事では、これらの課題を解決し、FastAPI + asyncpg で数千リクエスト/秒を安定して処理できる構成を実装例とともに紹介します。

## 解決アーキテクチャ

1. **asyncpg Pool**  
   - `asyncpg.create_pool()` で最大接続数を制御。  
   - `min_size` と `max_size` を適切に設定し、負荷時にスケールアウトしやすくします。  
2. **Statement Caching**  
   - `asyncpg` は `prepare()` でプリペアドステートメントをキャッシュできます。  
   - ルートハンドラ内で `await pool.acquire()` した後、`conn.prepare()` を使い、キャッシュキーを統一します。  
3. **FastAPI Lifespan**  
   - `@app.on_event("startup")` / `@app.on_event("shutdown")` でプールを初期化・クローズ。  
   - `async with` を使ってリソースを確実に解放。  
4. **非同期タスク**  
   - CPU 集約処理は `run_in_executor` で別スレッドにオフロード。  
   - `asyncio.to_thread`（Python 3.9+）を利用して簡潔に実装。  
5. **Docker Compose**  
   - `postgres` コンテナと FastAPI コンテナを同一ネットワークで起動。  
   - `environment` で `POSTGRES_PASSWORD` を設定し、`depends_on` で起動順序を保証。

## 実装コード

### 1. FastAPI + asyncpg アプリケーション

```python
# main.py
from fastapi import FastAPI, Depends
import asyncpg
import os
import asyncio

app = FastAPI()

# ---------- Lifespan ----------
@app.on_event("startup")
async def startup():
    """
    アプリ起動時に asyncpg の Connection Pool を作成
    """
    app.state.pool = await asyncpg.create_pool(
        dsn=os.getenv("DATABASE_URL"),
        min_size=5,          # 最小接続数
        max_size=20,         # 最大接続数
        timeout=30,          # 接続タイムアウト
    )
    # 事前にプリペアドステートメントをキャッシュ
    async with app.state.pool.acquire() as conn:
        await conn.prepare("SELECT * FROM users WHERE id = $1")

@app.on_event("shutdown")
async def shutdown():
    """
    アプリ停止時に Connection Pool をクローズ
    """
    await app.state.pool.close()

# ---------- 依存関係 ----------
async def get_pool() -> asyncpg.Pool:
    return app.state.pool

# ---------- ルート ----------
@app.get("/users/{user_id}")
async def get_user(user_id: int, pool: asyncpg.Pool = Depends(get_pool)):
    """
    ユーザー情報を取得
    """
    async with pool.acquire() as conn:
        # 既にキャッシュされたプリペアドステートメントを使用
        stmt = await conn.prepare("SELECT * FROM users WHERE id = $1")
        user = await stmt.fetchrow(user_id)
        if not user:
            return {"error": "Not found"}
        return dict(user)

# ---------- CPU 集約タスク ----------
@app.get("/heavy")
async def heavy_task():
    """
    CPU 集約タスクを別スレッドで実行
    """
    def compute():
        # 例: 大きな数値計算
        total = 0
        for i in range(10_000_000):
            total += i
        return total

    result = await asyncio.to_thread(compute)  # Python 3.9+ の簡潔な実装
    return {"result": result}
```

> **ポイント**  
> - `pool.prepare()` でプリペアドステートメントをキャッシュし、クエリコンパイルのオーバーヘッドを削減。  
> - `asyncio.to_thread` で CPU 集約処理を非同期イベントループから分離し、他のリクエストをブロックしないようにしています。

### 2. Docker Compose 設定

```yaml
# docker-compose.yml
version: "3.9"

services:
  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: appdb
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

  api:
    build: .
    depends_on:
      - db
    environment:
      DATABASE_URL: postgres://user:password@db:5432/appdb
    ports:
      - "8000:8000"
    command: uvicorn main:app --host 0.0.0.0 --port 8000 --workers 4

volumes:
  pgdata:
```

> **ポイント**  
> - `--workers 4` で Uvicorn のワーカー数を増やし、CPU コア数に合わせてスループットを向上。  
> - `depends_on` で DB が起動してから API を起動させることで、接続失敗を防止。

## ハマりやすい注意点

| 項目 | 説明 | 対策 |
|------|------|------|
| **接続数の過剰確保** | `max_size` を大きすぎる値に設定すると、PostgreSQL の `max_connections` を超えてエラーになる。 | `max_connections` を確認し、`max_size` を 1.5 倍程度に抑える。 |
| **プリペアドステートメントの無駄な再作成** | ルート内で毎回 `conn.prepare()` を呼

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
