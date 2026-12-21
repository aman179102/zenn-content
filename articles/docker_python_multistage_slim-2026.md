---
title: "PythonマイクロサービスのDockerイメージを80%軽量化する手法"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "devops", "linux", "performance"]
published: true
---

## 背景と課題

近年、クラウドネイティブ開発の主流はマイクロサービス化です。  
Pythonで書かれたAPIは開発速度と豊富なライブラリが魅力ですが、  
そのまま Docker イメージにすると **200 MB 以上** になることが多く、  
CI/CD パイプラインのビルド時間やレジストリの帯域幅、  
実行時のメモリ・CPU 負荷が増大します。  
さらに、デフォルトの `python:3.11-slim` でも不要なパッケージが残っているため、  
セキュリティリスクが高まります。

そこで、以下の要件を満たす軽量化手法を検討します。

| 要件 | 具体例 |
|------|--------|
| **multi‑stage build** | ビルド時に不要なビルドツールを除外 |
| **wheel caching** | 依存パッケージを再ビルドせずにキャッシュ |
| **non‑root execution** | コンテナ実行時に root 権限を持たないユーザー |
| **minimal distroless/slim runtime** | 必要最小限の OS ランタイム |

## 解決アーキテクチャ

以下の構成でイメージサイズを 80% 以上削減します。

```
┌───────────────────────┐
│ 1️⃣ Build Stage        │
│   ├─ python:3.11-slim │
│   │   ├─ install build‑deps
│   │   ├─ pip wheel cache
│   │   └─ build wheels
│   └─ COPY src/ → /app
│
├───────────────────────┤
│ 2️⃣ Runtime Stage      │
│   ├─ gcr.io/distroless/python3.11
│   │   ├─ COPY --from=build /app /app
│   │   ├─ COPY --from=build /usr/local/lib/python3.11/site‑packages /usr/local/lib/python3.11/site‑packages
│   │   └─ USER nonroot
│   └─ CMD ["python", "-m", "app.main"]
└───────────────────────┘
```

### 主要ポイント

1. **ビルドステージ**  
   * `python:3.11-slim` をベースに、ビルドに必要な `gcc`, `musl-dev` などをインストール。  
   * `pip wheel` で依存パッケージを wheel 形式でキャッシュし、再ビルドを回避。  
   * `--no-cache-dir` を付けてキャッシュディレクトリを削除。

2. **ランタイムステージ**  
   * `distroless/python3.11` は Python ランタイムだけを含む最小イメージ。  
   * `COPY --from=build` でビルド済みのアプリと wheel をコピー。  
   * `USER nonroot` で非 root 実行。

3. **非 root ユーザー作成**  
   * `adduser --disabled-password --gecos "" nonroot` でユーザーを作成し、権限を最小化。

## 実装コード

### Dockerfile（multi‑stage build + wheel caching）

```Dockerfile
# 1️⃣ Build Stage
FROM python:3.11-slim AS build

# 必要なビルドツールをインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    musl-dev \
    && rm -rf /var/lib/apt/lists/*

# 作業ディレクトリを作成
WORKDIR /app

# 依存パッケージを wheel 形式でキャッシュ
COPY pyproject.toml poetry.lock ./
RUN pip install --upgrade pip \
    && pip install --no-cache-dir poetry \
    && poetry export -f requirements.txt --output requirements.txt \
    && pip wheel --no-cache-dir -r requirements.txt -w /wheel_cache

# アプリケーションコードをコピー
COPY src/ .

# 2️⃣ Runtime Stage
FROM gcr.io/distroless/python3.11

# non-root ユーザーを作成
RUN adduser --disabled-password --gecos "" nonroot

# ビルド済みアプリと wheel をコピー
COPY --from=build /app /app
COPY --from=build /wheel_cache /wheel_cache

# 依存パッケージをインストール（wheel から）
RUN pip install --no-index --find-links=/wheel_cache -r /app/requirements.txt

# 作業ディレクトリ設定
WORKDIR /app

# non-root で実行
USER nonroot

# エントリポイント
CMD ["python", "-m", "app.main"]
```

### Python アプリ例（`src/app/main.py`）

```python
# src/app/main.py
from fastapi import FastAPI

app = FastAPI()

@app.get("/health")
async def health() -> dict:
    """ヘルスチェックエンドポイント"""
    return {"status": "ok"}
```

### Bash スクリプトでビルド＆プッシュ（CI 用）

```bash
#!/usr/bin/env bash
set -euo pipefail

IMAGE_NAME="gcr.io/my-project/python-microservice"
TAG="v1.0.0"

# Docker Build
docker build --progress=plain -t "$IMAGE_NAME:$TAG" .

# Push to GCR
docker push "$IMAGE_NAME:$TAG"
```

## ハマりやすい注意点

| 項目 | よくあるミス | 対策 |
|------|--------------|------|
| **wheel キャッシュ** | `pip wheel` で生成した wheel を `/wheel_cache` に保存し忘れる | `-w /wheel_cache` を必ず指定 |
| **依存パッケージのインストール** | `pip install -r requirements.txt` で再ビルドが発生 | `--no-index --find-links=/wheel_cache` を付与 |
| **非 root 実行** | `distroless` では `/app` の所有

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
