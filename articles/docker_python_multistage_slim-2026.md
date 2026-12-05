---
title: "Python製マイクロサービスのDockerイメージを80%軽量化する手法"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "devops", "linux", "performance"]
published: true
---

## 背景と課題
Pythonで書かれたマイクロサービスは、依存パッケージが多くなるとDockerイメージが膨らみやすいです。  
- **イメージサイズ**: 1.5 GB 以上になるケースが多い  
- **ビルド時間**: 依存パッケージのインストールが重い  
- **セキュリティ**: root権限で実行すると脆弱性が増える  

こうした課題を解決するために、**multi‑stage build** と **wheel caching**、**non‑root execution**、そして **distroless/slim runtime** を組み合わせた手法を紹介します。

## 解決アーキテクチャ
1. **ビルドステージ**  
   - Python 3.12 の公式イメージをベースに、必要なビルドツール（gcc, musl-dev など）をインストール  
   - `requirements.txt` をコピーし、`pip wheel` で wheels を作成  
   - wheels を `/wheels` ディレクトリに保存し、キャッシュとして利用  

2. **パッケージステージ**  
   - ビルド済み wheels を `pip install --no-index --find-links=/wheels` でインストール  
   - 依存パッケージを最小限に抑え、不要なキャッシュを削除  

3. **ランタイムステージ**  
   - `python:3.12-slim` をベースに、必要なライブラリのみをコピー  
   - `distroless/python3-debian12` を使うことで、シェルやパッケージマネージャを排除  
   - `non-root` ユーザー（`appuser`）で実行し、セキュリティを強化  

4. **ビルドキャッシュ**  
   - `docker buildx` を使い、`--cache-from` と `--cache-to` でビルドキャッシュを共有  
   - CI/CD で同一キャッシュを再利用することで、ビルド時間を短縮  

## 実装コード

### 1. Dockerfile（multi‑stage + wheel caching + distroless）

```Dockerfile
# ===== ビルドステージ =====
# Python 3.12 の公式イメージをベースにビルドツールを追加
FROM python:3.12-slim AS builder
WORKDIR /app

# 必要なビルドツールをインストール
RUN apt-get update && \
    apt-get install -y --no-install-recommends gcc musl-dev && \
    rm -rf /var/lib/apt/lists/*

# 依存パッケージを wheels に変換
COPY requirements.txt .
RUN pip install --upgrade pip && \
    pip wheel --wheel-dir=/wheels -r requirements.txt

# ===== パッケージステージ =====
# 依存パッケージをインストール
FROM python:3.12-slim AS package
WORKDIR /app
COPY --from=builder /wheels /wheels
COPY requirements.txt .

# wheels からインストール（キャッシュを利用）
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt

# アプリケーションコードをコピー
COPY . .

# ===== ランタイムステージ =====
# distroless で最小化
FROM gcr.io/distroless/python3-debian12
WORKDIR /app

# アプリケーションと依存パッケージをコピー
COPY --from=package /app /app

# non-root ユーザーを作成
RUN addgroup --system appgroup && \
    adduser --system --ingroup appgroup appuser

USER appuser

# エントリポイント
ENTRYPOINT ["python", "app/main.py"]
```

### 2. Bash スクリプト（ビルドキャッシュの再利用）

```bash
#!/usr/bin/env bash
set -euo pipefail

# Docker Buildx を使ってキャッシュを共有
docker buildx create --use --name mybuilder || true
docker buildx inspect --bootstrap

# キャッシュの取得
CACHE_FROM="type=registry,ref=repo/python-microservice:cache"
CACHE_TO="type=registry,ref=repo/python-microservice:cache,mode=max"

docker buildx build \
  --platform linux/amd64,linux/arm64 \
  --cache-from=$CACHE_FROM \
  --cache-to=$CACHE_TO \
  -t repo/python-microservice:latest \
  --push .
```

### 3. Python アプリケーション（環境変数を安全に読み込む例）

```python
# app/main.py
import os
from typing import Any

def get_env(key: str, default: Any = None) -> Any:
    """環境変数を安全に取得。存在しない場合は default を返す。"""
    return os.getenv(key, default)

def main() -> None:
    port = int(get_env("APP_PORT", 8000))
    debug = get_env("DEBUG", "false").lower() == "true"
    print(f"Starting API on port {port} (debug={debug})")

if __name__ == "__main__":
    main()
```

## ハマりやすい注意点
| 項目 | 注意点 | 解決策 |
|------|--------|--------|
| **wheel キャッシュの破損** | `pip wheel` で生成した wheels が古い Python バージョンで作られると、インストール時にエラーになる。 | `pip wheel --no-deps -r requirements.txt` で依存関係を明示的に除外し、`--no-build-isolation` を付けてビルド環境を固定。 |
| **ビルドキャッシュの同期** | CI で `--cache-from` を設定しても、ローカルキャッシュが無効になるとビルド時間が増える。 | `docker buildx bake` を使い、`--set *.cache-from=repo/python-microservice:cache` を一括で設定。 |
| **非 root ユーザーの権限** | `appuser` に必要なディレクトリ権限が無いと、アプリが起動できない。 | `RUN chown -R appuser:appgroup /app` を追加し、必要な

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
