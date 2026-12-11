---
title: "LLMから確実にJSON構造化出力を引き出すフォールバック設計"
emoji: "🤖"
type: "tech"
topics: ["ai", "llm", "python", "agents", "api"]
published: true
---

## 背景と課題
近年、OpenAI や Anthropic、Google Gemini など多様な LLM プロバイダーが登場し、API を通じて自然言語処理を行うケースが増えています。  
しかし、実際に「JSON 形式で構造化されたデータ」を返してもらうには、以下のような課題があります。

1. **プロバイダーごとに応答フォーマットが微妙に異なる**  
   - 例：`{\"name\": \"Alice\"}` と `{"name":"Alice"}` の差異がバリデーションエラーになる。
2. **レートリミットや一時的障害**  
   - 1 秒あたりのリクエスト数が上限に達すると 429 エラーが返る。
3. **フォールバックが不十分**  
   - あるプロバイダーが失敗した際に、別のプロバイダーへ自動で切り替えるロジックがないと、処理全体が停止してしまう。

本稿では、**JSON スキーマ検証**、**レートリミットに対する指数バックオフ**、そして **決定論的フォールバック** を組み合わせた、堅牢なマルチプロバイダー LLM パイプラインを設計・実装する方法を紹介します。

## 解決アーキテクチャ
以下のコンポーネントで構成されます。

| コンポーネント | 役割 | 主な技術 |
|----------------|------|----------|
| **Request Router** | 受信したリクエストをプロバイダーへ振り分ける | Python, FastAPI |
| **Rate Limiter** | API 呼び出し頻度を制御し、429 を回避 | `asyncio.Semaphore`, `time.sleep` |
| **JSON Schema Validator** | 返却データが期待通りか検証 | `jsonschema` |
| **Fallback Manager** | 失敗時に次のプロバイダーへ切り替える | 再帰的ロジック, deterministic order |
| **Logging & Metrics** | 失敗理由・成功率を可視化 | Prometheus, Loki |

### フロー
1. **リクエスト受信** → `Request Router` がプロバイダーリストを取得。  
2. **レートリミットチェック** → `Rate Limiter` が許可されるまで待機。  
3. **プロバイダー呼び出し** → `async` で実行。  
4. **JSON スキーマ検証** → `JSON Schema Validator` が失敗したら次へ。  
5. **フォールバック** → `Fallback Manager` が次のプロバイダーへ再試行。  
6. **成功時** → クライアントへ JSON を返却。  
7. **失敗時** → エラーレスポンスとメトリクスを送信。

## 実装コード

### 1. Python: マルチプロバイダー呼び出しとフォールバックロジック

```python
# main.py
import asyncio
import json
import logging
from typing import List, Dict, Any

import httpx
from jsonschema import validate, ValidationError

# ---------- 設定 ----------
PROVIDERS = [
    {"name": "openai", "endpoint": "https://api.openai.com/v1/chat/completions"},
    {"name": "anthropic", "endpoint": "https://api.anthropic.com/v1/messages"},
    {"name": "gemini", "endpoint": "https://api.google.com/v1/chat"},
]
API_KEYS = {
    "openai": "OPENAI_API_KEY",
    "anthropic": "ANTHROPIC_API_KEY",
    "gemini": "GEMINI_API_KEY",
}
JSON_SCHEMA = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer"},
    },
    "required": ["name", "age"],
}
RATE_LIMIT = 5  # 1 秒あたりの最大リクエスト数
BACKOFF_BASE = 1.0  # 秒
MAX_RETRIES = 3

# ---------- ロギング ----------
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

# ---------- レートリミッタ ----------
semaphore = asyncio.Semaphore(RATE_LIMIT)

async def call_provider(provider: Dict[str, str], prompt: str) -> Dict[str, Any]:
    """
    指定プロバイダーへリクエストを送信し、JSON を返却する。
    """
    headers = {
        "Authorization": f"Bearer {API_KEYS[provider['name']]}",
        "Content-Type": "application/json",
    }
    payload = {"model": "gpt-4o-mini", "messages": [{"role": "user", "content": prompt}]}
    async with httpx.AsyncClient() as client:
        response = await client.post(provider["endpoint"], headers=headers, json=payload, timeout=10.0)
        response.raise_for_status()
        return response.json()

async def safe_call(provider: Dict[str, str], prompt: str, retry: int = 0) -> Dict[str, Any]:
    """
    レートリミットと JSON 検証を行い、失敗時は再試行またはフォールバックへ。
    """
    async with semaphore:
        try:
            data = await call_provider(provider, prompt)
            # JSON スキーマ検証
            validate(instance=data, schema=JSON_SCHEMA)
            logger.info(f"[{provider['name']}] 成功")
            return data
        except (httpx.HTTPStatusError, ValidationError) as e:
            logger.warning(f"[{provider['name']}] 失敗: {e}")
            if retry < MAX_RETRIES:
                backoff = BACKOFF_BASE * (2 ** retry)
                await asyncio.sleep(backoff)
                return await safe_call(provider, prompt, retry + 1)
            else:
                raise

async def fallback_chain(prompt: str) -> Dict[str, Any]:
    """
    PROVIDERS の順序でフォールバックし、最終的に成功するまで試行。
    """
    for provider in PROVIDERS:
        try:
            return await safe_call(provider, prompt)
        except Exception as e:
            logger.error(f"[{provider['name']}] 失敗したため次へ: {e}")
            continue
    raise RuntimeError("全プロバイダーが失敗しました")

# ---------- エンドポイント ----------
async def main():
    prompt = "名前と年齢を JSON で返してください。"
    result = await fallback_chain(prompt)
    print(json.dumps(result, ensure_ascii=False, indent=2))

if __name__ == "__main__":
    asyncio.run(main())
```

> **ポイント**  
> * `asyncio.Semaphore` でレートリミットを実装。  
> * `jsonschema.validate` で構造化データを検証。  
> * 再試行は指数バックオフで行い、失敗時に次のプロバイダーへ切り替える。

### 2. TypeScript: JSON スキーマバリデーションと統合テスト

```typescript
// schema.ts
import Ajv from "ajv";

const ajv = new Ajv({ allErrors: true });

export const schema = {
  type: "object",
  properties: {
    name: { type: "string" },
    age: { type: "integer" },
  },
  required: ["name", "age"],
};

export const validate = ajv.compile(schema);
```

```typescript
//

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
