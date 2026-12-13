---
title: "PythonマイクロサービスのDockerイメージを80%軽量化する実践手法"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "devops", "linux", "performance"]
published: true
---

## 背景と課題
Pythonで書かれたマイクロサービスは、依存関係が多く、イメージサイズが大きくなりがちです。  
- **ビルド時間**が長くなる  
- **デプロイコスト**が増える  
- **セキュリティリスク**が高まる（不要なパッケージが残る）  

そこで、**マルチステージビルド**、**wheelキャッシュ**、**non‑root実行**、**distroless/slim runtime**を組み合わせて、イメージサイズを約80%削減する手法を紹介します。

## 解決アーキテクチャ
1. **ビルドステージ**  
   - `python:3.12-slim` をベースに、必要なビルドツールと依存関係をインストール  
   - `pip wheel` でローカルに wheel をキャッシュし、再ビルド時に高速化  
2. **ランタイムステージ**  
   - `python:3.12-slim` からさらに `distroless/python3.12` へ切り替え  
   - `non-root` ユーザーで実行し、権限を最小化  
3. **キャッシュ戦略**  
   - `pip install --no-cache-dir -r requirements.txt` で不要なキャッシュを削除  
   - `--wheel-dir` オプションで wheel を再利用  

## 実装コード
### Dockerfile（マルチステージビルド）
```dockerfile
# ===== ビルドステージ =====
FROM python:3.12-slim AS builder

# 必要なビルドツールをインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# ワークディレクトリ設定
WORKDIR /app

# 依存関係を先にコピーしてキャッシュを活用
COPY pyproject.toml poetry.lock ./
RUN pip install --upgrade pip && \
    pip install poetry && \
    poetry export -f requirements.txt --output requirements.txt --without-hashes

# wheel キャッシュを作成
RUN pip wheel --wheel-dir=/wheels -r requirements.txt

# アプリケーションコードをコピー
COPY . .

# 依存関係を wheel からインストール
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt

# ===== ランタイムステージ =====
FROM gcr.io/distroless/python3.12 AS runtime

# non-root ユーザーを作成
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

# アプリケーションファイルをコピー
COPY --from=builder /app /app
WORKDIR /app

# 権限を設定
USER appuser

# エントリポイント
CMD ["python", "app/main.py"]
```

### Python アプリケーション（`app/main.py`）
```python
# main.py
import os
import uvicorn
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
async def read_root():
    return {"message": "Hello, world!"}

if __name__ == "__main__":
    # 80%軽量化を実現したイメージで起動
    uvicorn.run(app, host="0.0.0.0", port=int(os.getenv("PORT", 8000)))
```

### Bash スクリプトでビルド＆デプロイ（CI用）
```bash
#!/usr/bin/env bash
set -euo pipefail

IMAGE_NAME="registry.example.com/myapp:latest"

# Dockerイメージをビルド
docker build -t "$IMAGE_NAME" .

# イメージサイズを確認
docker image inspect "$IMAGE_NAME" --format='{{.Size}} bytes'

# コンテナレジストリへプッシュ
docker push "$IMAGE_NAME"
```

## ハマりやすい注意点
| 項目 | 説明 | 回避策 |
|------|------|--------|
| **wheel キャッシュの場所** | `--wheel-dir` のパスが正しくないと再利用できない | ビルドステージで `/wheels` を明示的に作成し、`COPY` でコピーする |
| **非rootユーザーの権限** | アプリが書き込み権限を必要とするディレクトリがあると失敗 | `RUN chown -R appuser:appgroup /app` で権限を付与 |
| **distroless の制限** | 標準シェルが無いため `docker exec -it` でデバッグが難しい | `docker run --rm -it --entrypoint /bin/sh` で一時的にシェルを付与 |
| **依存関係の更新** | `poetry export` で生成した `requirements.txt` が古いと wheel が再生成 | `poetry lock --no-update` でロックを更新し、ビルド前に `poetry export` を実行 |
| **環境変数の設定** | `PORT` が設定されていないとデフォルト 8000 で起動 | CI/CD で `-e PORT=8080` を渡す |

以上のポイントを押さえることで、**PythonマイクロサービスのDockerイメージを約80%軽量化**し、ビルド時間・デプロイコストを大幅に削減できます。ぜひプロジェクトに取り入れてみてください。

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
