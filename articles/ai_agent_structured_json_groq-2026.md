---
title: "LLMからJSON構造化出力を確実に得るフォールバック設計と実装"
emoji: "🤖"
type: "tech"
topics: ["ai", "llm", "python", "agents", "api"]
published: true
---

## 背景と課題
近年、OpenAI や Anthropic など複数の LLM プロバイダーが登場し、API を通じて自然言語生成を行うケースが増えています。  
しかし、LLM は「自由度の高いテキスト」を返すため、JSON 形式で構造化したデータを確実に取得することは容易ではありません。  
主な課題は以下の通りです。

| 課題 | 詳細 |
|------|------|
| **JSON 失敗率** | LLM が期待したスキーマに合わない文字列を返すケースが頻発 |
| **レートリミット** | プロバイダーごとに API 呼び出し制限が異なり、超過するとエラーが発生 |
| **フォールバックの不確定性** | 1 つのプロバイダーが失敗した際に、別プロバイダーへ切り替えるロジックが不十分 |
| **デバッグの難しさ** | 失敗時にどのプロバイダーが原因かを特定しにくい |

これらを解決するために、**JSON Schema バリデーション**、**レートリミットに対するバックオフ**、そして **決定的なフォールバック** を組み込んだパイプラインを設計します。

## 解決アーキテクチャ
以下の図は、設計したマルチプロバイダー LLM パイプラインの概要です。

```
┌───────────────────────┐
│   ユーザー入力 (Prompt) │
└─────────────┬─────────┘
              │
              ▼
┌───────────────────────┐
│   JSON Schema Validator│
└───────┬───────────────┘
        │
        ▼
┌───────────────────────┐
│   LLM Provider 1 (OpenAI) │
└───────┬───────────────┘
        │ 失敗/レートリミット
        ▼
┌───────────────────────┐
│   フォールバックロジック │
└───────┬───────────────┘
        │
        ▼
┌───────────────────────┐
│   LLM Provider 2 (Anthropic) │
└───────┬───────────────┘
        │ 失敗/レートリミット
        ▼
┌───────────────────────┐
│   エラーレポート (JSON) │
└───────────────────────┘
```

### 主要コンポーネント
1. **JSON Schema Validator**  
   - `jsonschema` ライブラリでスキーマに対する検証を実施。  
   - 失敗時は `ValidationError` を投げ、フォールバックへ遷移。

2. **Rate‑Limit Backoff**  
   - `tenacity` を使い、HTTP 429 や 503 に対して指数バックオフを実装。  
   - `RetryError` が発生したら次のプロバイダーへ。

3. **Deterministic Fallback**  
   - 失敗したプロバイダーを記録し、同一リクエスト内で再試行しない。  
   - 失敗回数が上限に達したらエラーを返す。

4. **統一エラーレスポンス**  
   - どのプロバイダーが失敗したかを含む JSON で返却。  
   - デバッグを容易にする。

## 実装コード
以下では、Python で実装したサンプルパイプラインを示します。  
TypeScript での簡易フォールバック関数も併せて紹介します。

### Python: マルチプロバイダー LLM パイプライン

```python
import json
import time
from typing import Any, Dict, List

import openai
import anthropic
import tenacity
from jsonschema import validate, ValidationError

# ---------- 設定 ----------
OPENAI_API_KEY = "sk-..."
ANTHROPIC_API_KEY = "sk-..."
MAX_RETRIES = 3

# JSON Schema 定義
SCHEMA = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer"},
    },
    "required": ["name", "age"],
}

# ---------- バックオフデコレータ ----------
def retry_on_rate_limit(func):
    @tenacity.retry(
        retry=tenacity.retry_if_exception_type((openai.error.RateLimitError, anthropic.error.RateLimitError)),
        wait=tenacity.wait_exponential(multiplier=1, min=2, max=10),
        stop=tenacity.stop_after_attempt(MAX_RETRIES),
        reraise=True,
    )
    def wrapper(*args, **kwargs):
        return func(*args, **kwargs)

    return wrapper

# ---------- LLM 呼び出し ----------
@retry_on_rate_limit
def call_openai(prompt: str)

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
