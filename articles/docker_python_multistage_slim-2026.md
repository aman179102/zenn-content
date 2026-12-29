---
title: "Python製マイクロサービスのDockerイメージを80%軽量化する手法"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "devops", "linux", "performance"]
published: true
---

## 背景と課題
Pythonで書かれたマイクロサービスは、依存パッケージが多岐にわたるため、Dockerイメージが大きくなりがちです。  
- **ビルド時間**: 依存関係をすべてダウンロード・ビルドすると数分かかる。  
- **ランタイムサイズ**: 通常のDebianベースイメージは 200 MB 以上。  
- **セキュリティ**: rootユーザーで実行すると権限昇格リスクが高まる。  

こうした課題を解決するために、**マルチステージビルド**、**wheelキャッシュ**、**non‑root実行**、そして**distroless/slim runtime**を組み合わせた手法を紹介します。

## 解決アーキテクチャ
1. **ビルドステージ**  
   - `python:3.12-slim-bullseye` をベースに、必要なビルドツール（`build-essential` 等）をインストール。  
   - `pip install --upgrade pip` → `pip wheel` で wheel キャッシュを作成。  
   - 依存パッケージを wheel からインストールし、ビルドアーティファクトを残す。

2. **ランタイムステージ**  
   - `gcr.io/distroless/python3-debian12`（または `python:3.12-slim-bullseye` から `--no-install-recommends`）をベース。  
   - ビルドステージで生成した wheel とアプリケーションコードのみコピー。  
   - `USER nonroot` で非rootユーザーを作成し、実行権限を付与。

3. **キャッシュ戦略**  
   - `pip wheel` で生成した wheel を `--cache-dir` に保存し、次回ビルド時に再利用。  
   - Docker のレイヤーキャッシュを活用し、`requirements.txt` が変更されない限りビルド時間を短縮。

4. **最小限のランタイム**  
   - `distroless` イメージは不要なライブラリを排除し、サイズを 30 % まで削減。  
   - 必要に応じて `--no-install-recommends` を付けて `slim` イメージを使用。

## 実装コード
### Dockerfile（マルチステージビルド）
```dockerfile
# ===== ビルドステージ =====
FROM python:3.12-slim-bullseye AS builder

# 必要なビルドツールをインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends build-essential && \
    rm -rf /var/lib/apt/lists/*

# pip をアップグレード
RUN pip install --upgrade pip

# 依存パッケージを wheel でキャッシュ
WORKDIR /app
COPY requirements.txt .
RUN pip wheel --wheel-dir=/wheels -r requirements.txt

# アプリケーションコードをコピー
COPY src/ ./src

# ===== ランタイムステージ =====
FROM gcr.io/distroless/python3-debian12 AS runtime

# non-root ユーザーを作成
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

# 必要なファイルだけコピー
COPY --from=builder /wheels /wheels
COPY --from=builder /app/src /app/src

# ワーキングディレクトリ設定
WORKDIR /app/src

# 依存パッケージを wheel からインストール
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt

# ポート設定
EXPOSE 8000

# non-root で実行
USER appuser

# アプリケーション起動
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### requirements.txt（例）
```
fastapi==0.115.0
uvicorn[standard]==0.31.0
sqlalchemy==2.0.30
psycopg2-binary==2.9.9
```

### Python アプリケーション（`src/main.py`）
```python
from fastapi import FastAPI
from sqlalchemy import create_engine, text

app = FastAPI()

# データベース接続は環境変数で取得
DATABASE_URL = "postgresql://user:pass@db:5432/appdb"
engine = create_engine(DATABASE_URL, pool_pre_ping=True)

@app.get("/health")
async def health_check():
    """ヘルスチェックエンドポイント"""
    with engine.connect() as conn:
        result = conn.execute(text("SELECT 1"))
        return {"status": "ok", "db": result.scalar()}

@app.get("/items/{item_id}")
async def read_item(item_id: int):
    """アイテム取得エンドポイント"""
    with engine.connect() as conn:
        result = conn.execute(text("SELECT * FROM items WHERE id = :id"), {"id": item_id})
        item = result.fetchone()
        if not item:
            return {"error": "not found"}
        return dict(item)
```

## ハマりやすい注意点
| 項目 | ポイント | 具体例 |
|------|----------|--------|
| **wheel キャッシュの場所** | `--wheel-dir` で指定したディレクトリをビルドステージからランタイムステージへ正しくコピーする | `COPY --from=builder /wheels /wheels` |
| **非rootユーザーの権限** | アプリケーションが書き込みを行うディレクトリは `appuser` に書き込み権限を付与 | `RUN chown -R appuser:appgroup /app/src` |
| **依存関係の更新** | `requirements.txt` が変更された場合、wheel キャッシュが再生成される | `RUN pip wheel ...` を再実行 |
| **distroless イメージの制限** | 標準シェルが無いので `bash` スクリプトは動作しない | 必要なら `python:slim` を使用 |
| **環境変数の管理** | `DATABASE_URL` などは `docker-compose.yml` で設定し、`--env-file` で渡す | `docker run -e DATABASE_URL=...` |
| **ビルドキャッシュのクリア** | 依存関係が更新されてもキャッシュが残ると古い wheel が使われる | `docker builder prune --force` |

---

この手法を採用すると、ビルド時間は数分から数十秒に短縮され、イメージサイズは 200 MB から 60 MB 程度に軽量化できます。  
ぜひプロジェクトに取り入れて、デプロイの高速化とセキュリティ向上を実現してください。

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
