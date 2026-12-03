---
title: "LLMから確実にJSON構造化出力を引き出すフォールバック設計"
emoji: "🤖"
type: "tech"
topics: ["ai", "llm", "python", "agents", "api"]
published: true
---

## 背景と課題
近年、LLM（Large Language Model）を活用したデータ生成は多くの業務で不可欠になっています。  
しかし、実際にプロダクションで運用する際には以下のような課題が頻繁に発生します。

| 課題 | 具体例 |
|------|--------|
| **JSON構造化出力の不確実性** | モデルが期待通りにJSONを返さない、あるいは構文エラーが発生する。 |
| **レートリミット** | 複数プロバイダーを利用しても、APIキーのレートリミットに引っかかるとサービス停止。 |
| **フォールバックの不備** | 1つのプロバイダーが失敗した際に、別プロバイダーへ自動で切り替わらない。 |
| **データ整合性** | 生成されたJSONがスキーマに合致しない場合、後続処理でエラーになる。 |

これらを解決するために、**JSONスキーマ検証**、**レートリミットバックオフ**、**決定的フォールバック**を組み合わせたパイプライン設計が求められます。

## 解決アーキテクチャ
以下のような構成で、LLMから確実にJSONを取得し、障害時に安全にフォールバックできるようにします。

```
┌───────────────────────┐
│ ① プロバイダーリスト   │
│   - OpenAI GPT-4o      │
│   - Anthropic Claude   │
│   - Azure OpenAI       │
└─────────────┬─────────┘
              │
              ▼
┌───────────────────────┐
│ ② リクエストマネージャ │
│   - レートリミット検知 │
│   - バックオフロジック │
│   - フォールバック順序 │
└─────────────┬─────────┘
              │
              ▼
┌───────────────────────┐
│ ③ LLM呼び出しモジュール │
│   - JSONスキーマ検証   │
│   - 失敗時に次プロバイダーへ │
└─────────────┬─────────┘
              │
              ▼
┌───────────────────────┐
│ ④ 結果出力（JSON）     │
└───────────────────────┘
```

### 主なポイント
1. **JSON Schema Validation**  
   - `pydantic`（Python）や`zod`（TypeScript）でスキーマを定義し、必ず検証を通過するようにします。  
2. **Rate‑Limit Backoff**  
   - `Retry-After`ヘッダーを尊重し、指数バックオフで再試行します。  
3. **Deterministic Fallback**  
   - 失敗したプロバイダーを記録し、次回は別プロバイダーから開始。  
   - 失敗回数が閾値を超えたら、全プロバイダーをスキップしてエラーを返す。  

## 実装コード
以下では、Pythonで実装したサンプルを示します。  
TypeScript版のフォールバックロジックも併せて紹介します。

### 1. Python – LLM呼び出しとJSON検証

```python
# lmm_pipeline.py
import json
import time
import httpx
from typing import List, Dict, Any, Optional
from pydantic import BaseModel, ValidationError

# ① JSON スキーマ定義
class WeatherResponse(BaseModel):
    city: str
    temperature: float
    condition: str

# ② プロバイダー情報
PROVIDERS = [
    {"name": "openai", "endpoint": "https://api.openai.com/v1/chat/completions"},
    {"name": "anthropic", "endpoint": "https://api.anthropic.com/v1/messages"},
    {"name": "azure", "endpoint": "https://YOUR_AZURE_ENDPOINT.openai.azure.com/openai/deployments/your-deployment/chat/completions"},
]

# ③ レートリミットバックオフ設定
MAX_RETRIES = 5
BACKOFF_FACTOR = 2.0

def call_provider(provider: Dict[str, str], prompt: str) -> Optional[str]:
    """
    指定プロバイダーへリクエストを送信し、JSON文字列を返す。
    失敗時は None を返す。
    """
    headers = {"Content-Type": "application/json"}
    if provider["name"] == "openai":
        headers["Authorization"] = f"Bearer {OPENAI_API_KEY}"
    elif provider["name"] == "anthropic":
        headers["x-api-key"] = ANTHROPIC_API_KEY
    elif provider["name"] == "azure":
        headers["api-key"] = AZURE_API_KEY

    payload = {
        "model": "gpt-4o-mini",
        "messages": [{"role": "user", "content": prompt}],
        "response_format": {"type": "json_object"},
    }

    for attempt in range(1, MAX_RETRIES + 1):
        try:
            resp = httpx.post(provider["endpoint"], headers=headers, json=payload, timeout=30.0)
            if resp.status_code == 429:  # Rate limit
                wait = int(resp.headers.get("Retry-After", 1)) * (BACKOFF_FACTOR ** attempt)
                print(f"[{provider['name']}] Rate limit hit. Backing off for {wait}s.")
                time.sleep(wait)
                continue
            resp.raise_for_status()
            return resp.json()["choices"][0]["message"]["content"]
        except httpx.HTTPError as e:
            print(f"[{provider['name']}] Error: {e}. Attempt {attempt}/{MAX_RETRIES}.")
            time.sleep(BACKOFF_FACTOR ** attempt)
    return None

def get_weather(prompt: str) -> WeatherResponse:
    """
    複数プロバイダーを順に試し、JSONを検証して返す。
    """
    for provider in PROVIDERS:
        raw = call_provider(provider, prompt)
        if raw is None:
            continue
        try:
            data = json.loads(raw)
            return WeatherResponse(**data)  # スキーマ検証
        except (json.JSONDecodeError, ValidationError) as e:
            print(f"[{provider['name']}] Validation failed: {e}")
            continue
    raise RuntimeError("All providers failed to return valid JSON.")

# ④ 実行例
if __name__ == "__main__":
    prompt = "東京の今日の天気をJSONで返してください。"
    try:
        result = get_weather(prompt)
        print("✅ 取得成功:", result.json())
    except Exception as e:
        print("❌ 失敗:", e)
```

**ポイント解説**

- `response_format` を `json_object` に設定し、モデル側でJSON形式を返すように指示。  
- `pydantic` の `WeatherResponse` でスキーマを定義し、JSONの整合性を保証。  
- `Retry-After` ヘッダーを尊重し、指数バックオフで再試行。  
- 失敗したプロバイダーはスキップし、次のプロバイダーへ。  

### 2. TypeScript – フォールバックロジック（フロントエンド向け）

```typescript
//

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
