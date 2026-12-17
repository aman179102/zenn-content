---
title: "PythonマイクロサービスのDockerイメージを80%軽量化する実践手法"
emoji: "🐳"
type: "tech"
topics: ["docker", "python", "devops", "linux", "performance"]
published: true
---

## 背景と課題

近年、クラウドネイティブ開発では **Python** を使ったマイクロサービスが急速に普及しています。  
しかし、Python の標準的な Docker イメージは **1.5GB** 前後になることが多く、レジストリへのプッシュやデプロイ時に帯域を圧迫します。  
特に **Kubernetes** で多数の Pod を走らせる場合、イメージサイズは直接 **起動時間** と **リソース消費** に影響します。

主な課題は以下の通りです。

| 課題 | 具体例 |
|------|--------|
| 依存パッケージの重複 | `pip install` で同じライブラリを複数回ダウンロード |
| 開発環境と本番環境の差異 | `python:3.11-slim` でビルドし、`python:3.11` で実行するとサイズが増大 |
| root ユーザーでの実行 | セキュリティリスクが高く、不要な権限を持つ |
| イメージの再ビルド頻度 | 変更があるたびに全体を再ビルドすると時間がかかる |

## 解決アーキテクチャ

以下の手法を組み合わせることで、イメージサイズを **約 80%** 軽量化します。

1. **マルチステージビルド**  
   - ビルドステージで `pip install --no-cache-dir` を実行し、不要なキャッシュを削除  
   - 依存パッケージを **wheel** 形式でキャッシュし、再ビルド時に再利用

2. **wheel キャッシュの活用**  
   - `pip wheel` でビルド済みの wheel をローカルに保存  
   - 次回ビルド時に `--find-links` でローカルキャッシュを参照

3. **非 root ユーザーで実行**  
   - `USER appuser` を設定し、最小権限でアプリを起動  
   - `--no-root` オプションを使った `pip install` で root 権限を回避

4. **distroless/slim ランタイムイメージ**  
   - `gcr.io/distroless/python3` などの **distroless** イメージは OS ライブラリを含まないためサイズが大幅に削減  
   - `python:3.11-slim-buster` も軽量化に有効

5. **ビルドキャッシュの最適化**  
   - `docker buildx` と `--cache-from` / `--cache-to` を使用してビルドキャッシュを共有  
   - `--target` でビルドステージを分割し、変更がない部分は再ビルド不要

## 実装コード

### 1. Dockerfile（マルチステージビルド）

```dockerfile
# ---- ビルドステージ ----
FROM python:3.11-slim-buster AS builder

# 必要なビルドツールをインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# ワーキングディレクトリ設定
WORKDIR /app

# 依存パッケージを wheel 形式でキャッシュ
COPY requirements.txt .
RUN pip wheel --no-cache-dir -r requirements.txt -w /wheels

# アプリケーションコードをコピー
COPY . .

# 本番用にビルド済みの wheel をインストール
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt

# ---- ランタイムステージ ----
FROM gcr.io/distroless/python3-debian12

# 非 root ユーザーを作成
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

# アプリケーションファイルをコピー
COPY --from=builder /app /app
WORKDIR /app

# ポート設定
EXPOSE 8000

# 実行ユーザーを設定
USER appuser

# アプリケーション起動
CMD ["python", "app/main.py"]
```

> **ポイント**  
> * `pip wheel` でビルド済みの wheel を `/wheels` に保存し、次回ビルド時に再利用。  
> * `gcr.io/distroless/python3-debian12` は OS ライブラリを含まないため、最終イメージは **~200MB** 前後に抑えられます。

### 2. Python スクリプト（wheel キャッシュの生成）

```python
# scripts/generate_wheels.py
"""
wheel キャッシュを生成するスクリプト
"""

import subprocess
import sys
from pathlib import Path

REQUIREMENTS = Path("requirements.txt")
WHEEL_DIR = Path("wheels")

def main() -> None:
    WHEEL_DIR.mkdir(exist_ok=True)
    # pip wheel で wheel を生成
    subprocess.run(
        [
            sys.executable,
            "-m",
            "pip",
            "wheel",
            "--no-cache-dir",
            "-r",
            str(REQUIREMENTS),
            "-w",
            str(WHEEL_DIR),
        ],
        check=True,
    )
    print(f"Wheel files are saved to {WHEEL_DIR}")

if __name__ == "__main__":
    main()
```

> **使い方**  
> ```bash
> python scripts/generate_wheels.py
> ```  
> 生成された wheel は Dockerfile の `COPY --from=builder` で参照されます。

### 3. Bash スクリプト（ビルドとキャッシュ共有）

```bash
#!/usr/bin/env bash
# build.sh - Docker Build with cache sharing

set -euo pipefail

# Docker Buildx プラグインを有効化
docker buildx create --use

# キャッシュを共有するためのイメージ名
CACHE_IMAGE=repo/python-microservice-cache

# 1. キャッシュイメージをプル

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
