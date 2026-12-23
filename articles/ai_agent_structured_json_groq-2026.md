---
title: "LLMから確実にJSON構造化出力を引き出すフォールバック設計"
emoji: "🤖"
type: "tech"
topics: ["ai", "llm", "python", "agents", "api"]
published: true
---

## 背景と課題

近年、**LLM (Large Language Model)** を利用したデータ生成は多様な業務で採用されています。  
しかし、LLM は自然言語を生成することを前提としているため、**JSON 形式の構造化データ** を正確に返すことが保証されません。  
その結果、以下のような課題が発生します。

| 課題 | 影響 |
|------|------|
| **不整合な JSON** | データパイプラインが停止 |
| **レートリミット超過** | API 利用停止・料金増大 |
| **単一プロバイダー依存** | 可用性低下 |
| **不確定なフォールバック** | データ品質のばらつき |

これらを解決するには、**JSON スキーマ検証**、**レートリミットに対するバックオフ**、そして**決定的なフォールバック設計**が不可欠です。

## 解決アーキテクチャ

以下の構成で、LLM から確実に JSON を取得できるパイプラインを設計します。

```
┌─────────────────────┐
│ ① 受信リクエスト   │
└───────┬─────────────┘
        │
        ▼
┌─────────────────────┐
│ ② プロバイダー選択 │ ① 主要プロバイダー（OpenAI, Anthropic 等） ② 予備プロバイダー（Gemini, Azure 等）
└───────┬─────────────┘
        │
        ▼
┌─────────────────────┐
│ ③ JSON スキーマ検証 │ ① jsonschema で検証 ② 検証失敗時はフォールバックへ
└───────┬─────────────┘
        │
        ▼
┌─────────────────────┐
│ ④ レートリミット対策 │ ① Exponential Backoff ② 最大リトライ回数制御
└───────┬─────────────┘
        │
        ▼
┌─────────────────────┐
│ ⑤ フォールバック   │ ① 予備プロバイダーへリクエスト ② ローカルモデル（t5-small など）へ切り替え
└───────┬─────────────┘
        │
        ▼
┌─────────────────────┐
│ ⑥ 成功レスポンス   │ ① JSON 形式で返却 ② 失敗時はエラーメッセージ
└─────────────────────┘
```

### キーコンポーネント

| コンポーネント | 役割 |
|----------------|------|
| **ProviderManager** | 複数プロバイダーを順に試し、失敗時に次へ移行 |
| **SchemaValidator** | `jsonschema` でスキーマ検証 |
| **BackoffHandler** | `tenacity` で指数バックオフ |
| **FallbackEngine** | 予備プロバイダー・ローカルモデルへ切り替え |
| **Logger** | 失敗原因を詳細に記録 |

## 実装コード

### 1. Python: LLM 呼び出しとフォールバックロジック

```python
# lmm_fallback.py
import json
import logging
from typing import List, Dict, Any
import httpx
from jsonschema import validate, ValidationError
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

# JSON スキーマ定義
SCHEMA = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer"},
        "email": {"type": "string", "format": "email"}
    },
    "required": ["name", "age", "email"]
}

# プロバイダー情報
PROVIDERS = [
    {"name": "OpenAI", "url": "https://api.openai.com/v1/chat/completions", "api_key": "OPENAI_KEY"},
    {"name": "Anthropic", "url": "https://api.anthropic.com/v1/messages", "api_key": "ANTHROPIC_KEY"},
    # 予備プロバイダー
    {"name": "Gemini", "url": "https://api.gemini.com/v1/chat", "api_key": "GEMINI_KEY"},
]

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def build_payload(prompt: str) -> Dict[str, Any]:
    """LLM 用プロンプトを構築"""
    return {
        "model": "gpt-4o-mini",
        "messages": [{"role": "user", "content": prompt}],
        "response_format": {"type": "json_object"}
    }

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10),
    retry=retry_if_exception_type((httpx.RequestError, httpx.HTTPStatusError))
)
def call_provider(provider: Dict[str, str], payload: Dict[str, Any]) -> Dict[str, Any]:
    """単一プロバイダーへのリクエスト"""
    headers = {"Authorization": f"Bearer {provider['api_key']}", "Content-Type": "application/json"}
    with httpx.Client(timeout=10) as client:
        response = client.post(provider["url"], headers=headers, json=payload)
        response.raise_for_status()
        return response.json()

def validate_json(data: Dict[str, Any]) -> bool:
    """JSON スキーマ検証"""
    try:
        validate(instance=data, schema=SCHEMA)
        return True
    except ValidationError as e:
        logger.warning(f"Schema validation failed: {e.message}")
        return False

def get_structured_output(prompt: str) -> Dict[str, Any]:
    """メインエントリポイント"""
    payload = build_payload(prompt)

    for provider in PROVIDERS:
        logger.info(f"Trying provider: {provider['name']}")
        try:
            raw = call_provider(provider, payload)
            # 例: OpenAI なら raw['choices'][0]['message']['content']
            content = raw.get("choices", [{}])[0].get("message", {}).get("content", "")
            data = json.loads(content)
            if validate_json(data):
                logger.info("JSON validation succeeded")
                return data
            else:
                logger.info("JSON validation failed, moving to next provider")

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
