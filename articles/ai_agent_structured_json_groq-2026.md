---
title: "LLMから確実にJSON構造化出力を引き出すフォールバック設計"
emoji: "🤖"
type: "tech"
topics: ["ai", "llm", "python", "agents", "api"]
published: true
---

## 背景と課題

近年、OpenAI GPT‑4 などの大型言語モデル（LLM）が多様な業務で活用されています。  
しかし、実際に「JSON構造化出力」を得る際に直面する主な課題は次の通りです。

| 課題 | 具体例 | 影響 |
|------|--------|------|
| **出力形式の揺らぎ** | プロンプトに対して「JSON」と指示しても、モデルが自由にテキストを書き込むケース | データパイプラインが壊れる |
| **レートリミット** | 複数リクエストを連続で送ると API が 429 を返す | 連続処理が止まる |
| **プロバイダー間の差異** | OpenAI と Anthropic で同じプロンプトを送ってもフォーマットが異なる | フォールバックが難しい |
| **エラー時の再試行** | 失敗時に単純にリトライすると同じエラーが繰り返される | 無駄な API コールが増える |

これらを解決するために、**JSON スキーマ検証**、**レートリミットに対するバックオフ**、そして **決定的なフォールバック** を組み合わせたパイプライン設計が必要です。

---

## 解決アーキテクチャ

以下の図は、典型的なマルチプロバイダー LLM パイプラインの構成です。

```
┌─────────────────────┐
│ ① プロンプト生成     │
└───────┬──────────────┘
        │
┌───────▼──────────────┐
│ ② LLM 呼び出し (OpenAI) │
│     ├─ 429 → ②b      │
│     └─ 失敗 → ③      │
└───────┬──────────────┘
        │
┌───────▼──────────────┐
│ ②b LLM 呼び出し (Anthropic) │
│     ├─ 429 → ②c      │
│     └─ 失敗 → ③      │
└───────┬──────────────┘
        │
┌───────▼──────────────┐
│ ②c LLM 呼び出し (Claude) │
│     └─ 失敗 → ③      │
└───────┬──────────────┘
        │
┌───────▼──────────────┐
│ ③ JSON スキーマ検証  │
│     ├─ 合格 → ④      │
│     └─ 不合格 → ⑤      │
└───────┬──────────────┘
        │
┌───────▼──────────────┐
│ ④ 成功レスポンス返却 │
└──────────────────────┘
```

### 主要コンポーネント

| コンポーネント | 役割 | 実装ポイント |
|----------------|------|--------------|
| **プロンプト生成** | 目的に合わせた JSON スキーマを埋め込む | スキーマを文字列化し、プロンプトに挿入 |
| **マルチプロバイダー呼び出し** | 1 つのプロバイダーが失敗したら次へ | `asyncio` で並列化し、失敗時にフォールバック |
| **レートリミット対策** | 429 エラー時に指数バックオフ | `asyncio.sleep` で遅延 |
| **JSON スキーマ検証** | 受け取った文字列をスキーマに照合 | `jsonschema` ライブラリ |
| **フォールバック** | 失敗時にデフォルト値を返却 | 予め定義したデフォルト JSON |

---

## 実装コード

### 1. Python: マルチプロバイダー呼び出しと JSON 検証

```python
import asyncio
import json
import httpx
from jsonschema import validate, ValidationError

# ① スキーマ定義
SCHEMA = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer"},
        "email": {"type": "string", "format": "email"}
    },
    "required": ["name", "age", "email"]
}

# ② プロンプト生成
def build_prompt(schema: dict) -> str:
    return (
        f"以下のJSON構造に従って回答してください。\n"
        f"スキーマ: {json.dumps(schema)}\n"
        "質問: 田中さんの情報を教えてください。"
    )

# ③ LLM 呼び出し（OpenAI 例）
async def call_openai(prompt: str) -> str:
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            "https://api.openai.com/v1/chat/completions",
            headers={"Authorization": f"Bearer {OPENAI_KEY}"},
            json={
                "model": "gpt-4o-mini",
                "messages": [{"role": "user", "content": prompt}],
                "temperature": 0,
            },
            timeout=30.0,
        )
        resp.raise_for_status()
        return resp.json()["choices"][0]["message"]["content"]

# ④ フォールバックロジック
async def fetch_with_fallback(prompt: str) -> dict:
    providers = [call_openai, call_anthropic, call_claude]  # 省略
    backoff = 1.0
    for provider in providers:
        try:
            raw = await provider(prompt)
            # ⑤ JSON 検証
            data = json.loads(raw)
            validate(instance=data, schema=SCHEMA)
            return data
        except (httpx.HTTPStatusError, ValidationError, json.JSONDecodeError) as e:
            # 429 なら指数バックオフ
            if isinstance(e, httpx.HTTPStatusError) and e.response.status_code == 429:
                await asyncio.sleep(backoff)
                backoff = min(backoff * 2, 32)
                continue
            # それ以外は次のプロバイダーへ
            continue
    # ⑥ すべて失敗したらデフォルト
    return {"name": "Unknown", "age": 0, "email": "unknown@example.com"}

# ⑦ 実行
async def main():
    prompt = build_prompt(SCHEMA)
    result = await fetch_with_fallback(prompt)
    print("✅ 成功:", result)

if __name__ == "__main__":
    asyncio.run(main())
```

> **ポイント**  
> * `jsonschema.validate` でスキーマ検証を行い、失敗した場合はフォールバック。  
> * `httpx.HTTPStatusError` で 429 を検知し、指数バックオフを実装。  
> * すべてのプロバイダーが失敗した場合はデフォルト値を返却。

### 2. TypeScript: レートリミット対策とフォールバック

```ts
import fetch from 'node-fetch';
import Ajv from 'ajv';

const ajv = new Ajv();
const schema = {
  type: 'object',
  properties: {
    name: { type: 'string' },
    age: { type: 'integer' },
    email: { type: 'string', format

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
