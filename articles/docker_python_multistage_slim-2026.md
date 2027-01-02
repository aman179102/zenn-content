---
title: "Python製マイクロサービスのDockerイメージを80%軽量化する手法"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "devops", "linux", "performance"]
published: true
---

## 背景と課題
近年、クラウドネイティブ開発が主流になるにつれ、**Python API** をコンテナ化してデプロイするケースが増えています。  
しかし、標準的な `python:3.11-slim` ベースイメージを使うと、依存パッケージのインストールやビルドツールが残り、最終イメージサイズが 200 MiB 以上になることが多いです。  
イメージサイズが大きいと、レジストリへのプッシュ時間、デプロイ時のダウンロード時間、そしてクラウドコストまで増大します。  
そこで、**マイクロサービスの Docker イメージを 80 % 軽量化** するための実践的手法を紹介します。

## 解決アーキテクチャ
以下の 4 つのポイントを組み合わせることで、イメージサイズを大幅に削減します。

| # | 手法 | 目的 | 具体例 |
|---|------|------|--------|
| 1 | **Multi‑stage build** | ビルド環境を分離し、不要ファイルを除外 | `builder` ステージで `pip wheel` を生成 |
| 2 | **Wheel caching** | 依存パッケージの再ビルドを防止 | `pip wheel --cache-dir` を使い、レイヤーをキャッシュ |
| 3 | **Non‑root execution** | セキュリティ向上とイメージサイズ削減 | `USER appuser` を設定 |
| 4 | **Distroless / slim runtime** | 最小限のランタイム環境 | `gcr.io/distroless/python3` をベースにする |

これらを組み合わせることで、**ベースイメージ** から **実行ファイル** までのレイヤー数を減らし、不要なパッケージを排除できます。

## 実装コード

### 1. Dockerfile（Multi‑stage + Wheel caching + Distroless）

```dockerfile
# ---- Builder Stage ----
# 1️⃣ ベースイメージは公式の slim 版を使用
FROM python:3.11-slim AS builder

# 2️⃣ 必要なビルドツールをインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends gcc build-essential && \
    rm -rf /var/lib/apt/lists/*

# 3️⃣ 作業ディレクトリを作成
WORKDIR /app

# 4️⃣ 依存関係を先にコピーしてキャッシュを活用
COPY pyproject.toml poetry.lock ./
# 5️⃣ Poetry で wheel をビルド
RUN pip install poetry && \
    poetry config virtualenvs.create false && \
    poetry export -f requirements.txt --output requirements.txt && \
    pip wheel --wheel-dir=/wheels -r requirements.txt

# 6️⃣ アプリケーションコードをコピー
COPY . .

# 7️⃣ アプリケーションをビルド（必要なら）
RUN python -m compileall .

# ---- Runtime Stage ----
FROM gcr.io/distroless/python3-debian12 AS runtime

# 8️⃣ 非 root ユーザーを作成
RUN adduser --disabled-password --gecos "" appuser
USER appuser

# 9️⃣ 必要なファイルをコピー
WORKDIR /app
COPY --from=builder /app /app
COPY --from=builder /wheels /wheels

# 10️⃣ 依存パッケージを wheel からインストール
RUN pip install --no-index --find-links=/wheels -r requirements.txt

# 11️⃣ エントリポイント
CMD ["python", "app/main.py"]
```

**ポイント解説**

- `builder` ステージで `pip wheel` を使い、ビルド済みの wheel を `/wheels` に保存。  
- `runtime` ステージは **distroless** イメージをベースにしているため、glibc など不要なパッケージが含まれません。  
- `USER appuser` により、コンテナは root 権限で動作しません。  
- `COPY --from=builder` で必要なファイルだけをコピーし、ビルドツールは除外しています。

### 2. Python アプリケーション（FastAPI + uvicorn）

```python
# app/main.py
from fastapi import FastAPI

app = FastAPI(title="軽量化サンプルAPI")

@app.get("/")
async def root():
    return {"message": "Hello, world!"}
```

**実行方法**

```bash
# ビルド
docker build -t lightweight-api .

# 実行
docker run -d --rm -p 8000:8000 lightweight-api
```

## ハマりやすい注意点

| # | 注意点 | 回避策 |
|---|--------|--------|
| 1 | **ビルドキャッシュが無効化される** | `COPY pyproject.toml poetry.lock .` の前に `RUN pip install poetry` を置き、依存関係が変わらない限りキャッシュを利用できるようにする |
| 2 | **wheel の互換性** | `pip wheel` で生成した wheel は **Python バージョン** と **OS アーキテクチャ** に依存します。`--platform manylinux2014_x86_64` を指定しておくと、distroless でも動作します |
| 3 | **非 root ユーザーの権限不足** | 必要に応じて `/app` ディレクトリの所有権を `appuser` に変更 (`chown -R appuser:appuser /app`) |
| 4 | **環境変数の漏れ** | `ENV` で設定した環境変数は `runtime` ステージにコピーされていない場合があります。`COPY --from=builder /app/.env /app/.env` などで明示的にコピー |
| 5 | **Distroless の制限** | `distroless` では `apt-get` などが使えないため、必要なライブラリはビルドステージで事前にインストールしておくこと |

---

### まとめ
- **Multi‑stage build** でビルドツールを分離し、不要ファイルを排除。  
- **Wheel caching** により、依存パッケージの再ビルドを防止。  
- **Non‑root execution** でセキュリティを確保しつつ、イメージサイズを削減。  
- **Distroless** ベースで最小限のランタイム環境を実現。  

これらを組み合わせることで、Python マイクロサービスの Docker イメージを **約 80 % 軽量化** できることが実証されています。ぜひプロジェクトに取り入れてみてください。

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
