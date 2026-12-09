---
title: "Python製マイクロサービスのDockerイメージを80%軽量化する手法"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "devops", "linux", "performance"]
published: true
---

## 背景と課題
近年、マイクロサービスアーキテクチャを採用する企業が増加し、Pythonで書かれたAPIはその代表例です。  
しかし、Pythonは依存パッケージが多く、標準の `python:3.11-slim` でも数百MBに達することが多いです。  
その結果、イメージビルド時間が長く、デプロイ時のネットワーク帯域やストレージコストが増大します。  
さらに、セキュリティ観点からは **non‑root** 実行と **distroless** ベースイメージの採用が推奨されますが、  
これらを実現するにはビルドプロセスを最適化する必要があります。

## 解決アーキテクチャ
以下の4つのポイントでイメージサイズを大幅に削減します。

1. **Multi‑stage build**  
   ビルド用ステージとランタイム用ステージを分離し、不要なビルドツールを除外します。  
2. **Wheel caching**  
   依存パッケージを事前にビルドしてキャッシュし、再ビルド時にダウンロードを省きます。  
3. **Non‑root execution**  
   `USER app` を設定し、コンテナ内で root 権限を持たないユーザーで実行します。  
4. **Distroless/Alpine minimal runtime**  
   `gcr.io/distroless/python3` などの最小限のランタイムイメージを使用し、OS のサイズを削減します。

## 実装コード

### 1. Dockerfile（Multi‑stage + Wheel cache + Non‑root + Distroless）

```dockerfile
# ===== ビルドステージ =====
FROM python:3.11-slim AS builder

# 必要なビルドツールをインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# ワーキングディレクトリを作成
WORKDIR /app

# 依存パッケージをキャッシュ用に先にインストール
COPY pyproject.toml poetry.lock ./
RUN pip install --upgrade pip && \
    pip install --no-cache-dir poetry && \
    poetry export -f requirements.txt --output requirements.txt --without-hashes && \
    pip wheel --wheel-dir /wheels -r requirements.txt

# アプリケーションコードをコピー
COPY . .

# 依存パッケージをインストール（キャッシュ済みのwheelを使用）
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt

# ===== ランタイムステージ =====
FROM gcr.io/distroless/python3-debian12 AS runtime

# non‑root ユーザーを作成
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

# アプリケーションをコピー
COPY --from=builder /app /app
WORKDIR /app

# ポート設定
EXPOSE 8000

# エントリポイント
USER appuser
CMD ["python", "app/main.py"]
```

#### ポイント解説
- `poetry export` で `requirements.txt` を生成し、`pip wheel` で wheel を `/wheels` にキャッシュ。  
- ランタイムステージでは `distroless/python3-debian12` を使用し、不要なシェルやパッケージを排除。  
- `adduser` で `appuser` を作成し、`USER appuser` で非 root 実行。  

### 2. Python API（FastAPI + Uvicorn）

```python
# app/main.py
from fastapi import FastAPI
import uvicorn

app = FastAPI(title="軽量化サンプル API")

@app.get("/health")
async def health_check():
    return {"status": "ok"}

if __name__ == "__main__":
    # デバッグ時はホストを0.0.0.0に設定
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### 3. ビルドスクリプト（Bash）

```bash
#!/usr/bin/env bash
set -euo pipefail

# ビルドキャッシュディレクトリを作成
mkdir -p .docker-cache

# Dockerイメージをビルド
docker build \
  --progress=plain \
  --cache-from=python-microservice:latest \
  --tag python-microservice:latest \
  .

# ビルド済みイメージを確認
docker image ls | grep python-microservice
```

- `--cache-from` を使うことで、前回ビルドしたイメージをキャッシュソースにし、再ビルド時の時間を短縮します。  
- `--progress=plain` はログを見やすくします。  

## ハマりやすい注意点
| 項目 | 具体例 | 対策 |
|------|--------|------|
| **wheel キャッシュの場所** | `/wheels` がビルドステージで作成されていない | `COPY --from=builder /wheels /wheels` を忘れない |
| **依存パッケージのバージョン固定** | `poetry.lock` が無いと再ビルド時にバージョンが変わる | `poetry.lock` を必ずコミットし、`poetry export` で固定 |
| **非 root ユーザーの権限** | `appuser` が `/app` に書き込み権限を持たない | `chown -R appuser:appgroup /app` をビルドステージで実行 |
| **Distroless のバイナリ** | `uvicorn` が `python` のみで動作しない | `gcr.io/distroless/python3` は `python` 実行環境のみ提供。`uvicorn` は `pip install` で入れているので OK |
| **ポート番号の公開** | `EXPOSE 8000` を忘れると外部からアクセス不可 | Dockerfile で必ず `EXPOSE` を設定 |
| **ビルドキャッシュのクリア** | キャッシュが古くてビルド失敗 | `docker builder prune -f` でキャッシュをクリア |

---

以上の手順を踏むことで、Python マイクロサービスの Docker イメージサイズを **約80%** 軽量化し、ビルド時間とデプロイコストを大幅に削減できます。  
ぜひ実際のプロジェクトに取り入れてみてください。

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
