---
title: "PythonマイクロサービスDockerイメージを80%軽量化する実践手法"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "devops", "linux", "performance"]
published: true
---

## 背景と課題
近年、Pythonで書かれたマイクロサービスは、APIゲートウェイやサービスメッシュと組み合わせてデプロイされるケースが増えています。  
しかし、標準的な `python:3.11-slim` ベースイメージを使うだけでは、**依存関係のインストールやビルドツールが多く、最終イメージが 200 MB 以上になる**ことが多いです。  
このままでは、レジストリへのプッシュ時間、ネットワーク帯域、クラウドのストレージコストが増大し、CI/CD のスピードも低下します。  
そこで、**Docker multi‑stage build** と **wheel caching**、**non‑root execution**、**distroless/slim runtime** を組み合わせて、イメージサイズを 80 % まで削減する手法を紹介します。

## 解決アーキテクチャ
1. **ビルドステージ**  
   - `python:3.11-slim` をベースに、ビルドツール（`pip`, `build`, `wheel`）をインストール。  
   - 依存関係を `requirements.txt` から `pip wheel` でローカルにキャッシュ。  
   - `setup.py` でビルドした wheel を `/wheels` に保存。

2. **テストステージ**  
   - ビルドステージで生成した wheel をコピーし、テストを実行。  
   - テストが成功したら、wheel を次のステージへ渡す。

3. **ランタイムステージ**  
   - `gcr.io/distroless/python3`（または `python:3.11-slim` の最小化版）をベースに、必要な wheel だけをインストール。  
   - `USER nonroot` で非 root 実行。  
   - `CMD ["python", "app/main.py"]` でアプリ起動。

4. **キャッシュ戦略**  
   - `pip wheel` で生成した wheel を Docker キャッシュに残すことで、依存関係の再ビルドを回避。  
   - `--cache-dir` を `/root/.cache/pip` に設定し、キャッシュを `/cache` ボリュームにマウント。

5. **最小化**  
   - `distroless` で不要なシェルやパッケージを削除。  
   - `--no-cache-dir` で pip のキャッシュを残さない。  
   - `--platform=linux/amd64` を明示して、不要なアーキテクチャ層を除外。

## 実装コード

### Dockerfile（multi‑stage build + wheel caching）
```dockerfile
# ===== ビルドステージ =====
FROM python:3.11-slim AS builder

# 必要なビルドツールをインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# pip を最新版にアップグレード
RUN pip install --no-cache-dir --upgrade pip setuptools wheel build

# ワーキングディレクトリを作成
WORKDIR /app

# 依存関係をキャッシュ用にビルド
COPY requirements.txt .
RUN pip wheel --wheel-dir=/wheels -r requirements.txt

# アプリケーションコードをコピー
COPY . .

# wheel をビルド
RUN python -m build --wheel --outdir /wheels

# ===== テストステージ =====
FROM builder AS tester

# テスト用に wheel をインストール
RUN pip install --no-cache-dir /wheels/*.whl

# テスト実行（例: pytest）
RUN pip install --no-cache-dir pytest
RUN pytest tests/

# ===== ランタイムステージ =====
FROM gcr.io/distroless/python3 AS runtime

# non-root ユーザーを作成
RUN addgroup --gid 1000 appgroup && \
    adduser --uid 1000 --gid 1000 --disabled-password appuser

# 必要な wheel をインストール
COPY --from=builder /wheels/*.whl /tmp/wheels/
RUN pip install --no-cache-dir /tmp/wheels/*.whl

# アプリケーションコードをコピー
COPY --from=builder /app /app
WORKDIR /app

# non-root で実行
USER appuser

# エントリポイント
CMD ["python", "app/main.py"]
```

### Python アプリ（`app/main.py`）
```python
# app/main.py
import os
import logging
from fastapi import FastAPI

app = FastAPI()
logging.basicConfig(level=logging.INFO)

@app.get("/")
def read_root():
    # 環境変数を確認して、デプロイ環境を判定
    env = os.getenv("APP_ENV", "development")
    logging.info(f"Running in {env} environment")
    return {"message": f"Hello from FastAPI ({env})"}
```

### Bash スクリプト（ローカルキャッシュ用）
```bash
#!/usr/bin/env bash
# cache_wheels.sh
# 依存関係の wheel をローカルキャッシュに保存しておく
set -euo pipefail

CACHE_DIR=./wheel_cache
mkdir -p "$CACHE_DIR"

# requirements.txt から wheel をビルド
pip wheel --wheel-dir="$CACHE_DIR" -r requirements.txt

echo "Wheel cache updated at $CACHE_DIR"
```

## ハマりやすい注意点
| 項目 | 詳細 | 解決策 |
|------|------|--------|
| **ビルドキャッシュの有効期限** | Docker のキャッシュはレイヤー単位で管理されるため、`requirements.txt` が変更されるとキャッシュが無効になる。 | `COPY requirements.txt .` の直後に `RUN pip wheel ...` を配置し、`requirements.txt` の変更時だけ再ビルドされるようにする。 |
| **非 root 実行時の権限** | `distroless` では `/app` の所有者が root のままになると、`appuser` が書き込みできない。 | `RUN chown -R appuser:appgroup /app` をランタイムステージに追加。 |
|

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
