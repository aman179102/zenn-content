---
title: "FastAPI × asyncpgで高スループットAPIを構築する実践パターン"
emoji: "⚡"
type: "tech"
topics: ["python", "fastapi", "postgresql", "asyncio", "backend"]
published: true
---

## 背景と課題
FastAPI は非同期 I/O を前提とした高速な Web フレームワークですが、データベースアクセスがボトルネックになるケースが多いです。  
特に PostgreSQL を利用する場合、`asyncpg` を使っても **connection pooling** と **statement caching** を適切に構成しないと、リクエスト数が増えるとスループットが急激に低下します。  
また、FastAPI の **lifespan** コンテキストを使わずに毎リクエストで接続を確立したり、同期 I/O を呼び出したりすると **event-loop blocking** が発生し、スケールアウトが難しくなります。

本記事では、以下のポイントを実装例と共に紹介します。

- `asyncpg` の **connection pool** を FastAPI の lifespan で管理
- **statement caching**（prepared statement）を有効活

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
