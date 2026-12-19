---
title: "LLMから確実にJSON構造化出力を引き出すフォールバック設計"
emoji: "🤖"
type: "tech"
topics: ["ai", "llm", "python", "agents", "api"]
published: true
---

## 背景と課題

近年、LLM（Large Language Model）を活用したデータ生成パイプラインが急速に普及しています。  
しかし、実運用では以下のような問題が頻繁に発生します。

| 問題 | 具体例 |
|------|--------|
| **JSON構造化失敗** | モデルが期待するスキーマに沿わないテキストを返す |
| **レートリミット** | APIキーの利用制限に引っかかり、リクエストが失敗 |
| **プロバイダー切替** | 1つのサービスがダウンした際に他サービスへ切り替えが必要 |
| **非決定性** | 同じ入力に対して毎回異なる出力が返るため、再現性が担保できない |

これらの課題を解決するために、**JSONスキーマ検証**、**レートリミットバックオフ**、**決定的フォールバック**を組み合わせた堅牢なパイプライン設計が求められます。

## 解決アーキテクチャ

### 1. マルチプロバイダー構成

| コンポーネント | 役割 |
|----------------|------|
| `ProviderClient` | 各LLMプロバイダー（OpenAI, Anthropic, Gemini 等）へのラッパー |
| `RateLimiter` | API呼び出し頻度を制御し、レートリミットに引っかからないようにする |
| `JSONValidator` | 返却されたテキストをJSONに変換し、スキーマに合致するか検証 |
| `FallbackManager` | 失敗時に次のプロバイダーへフェイルオーバー |

### 2. フロー

1. **入力** → `ProviderClient`（順番に試す）  
2. **レスポンス** → `JSONValidator`  
   - 成功 → 返却  
   - 失敗 → `FallbackManager` で次のプロバイダーへ  
3. **レートリミット**  
   - `RateLimiter` が制限に達したら **指数バックオフ** を実装  
4. **ログ**  
   - 失敗理由、プロバイダー名、タイムスタンプを記録し、後日分析に活用

### 3. スキーマ設計

```json
{
  "type": "object",
  "properties": {
    "name": { "type": "string" },
    "age":  { "type": "integer", "minimum": 0 },
    "email": { "type": "string", "format": "email" }
  },
  "required": ["name", "email"]
}
```

このスキーマを `JSONValidator` で検証し、合致しない場合は自動でフォールバックをトリガーします。

## 実装コード

### Python: マルチプロバイダー・レートリミット・JSON検証

```python
import time
import json
import requests
from typing import List, Dict, Any
from jsonschema import validate, ValidationError

# ---------- JSONスキーマ ----------
SCHEMA = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "age": {"type": "integer", "minimum": 0},
        "email": {"type": "string", "format": "email"}
    },
    "required": ["name", "email"]
}

# ---------- レートリミッタ ----------
class RateLimiter:
    def __init__(self, max_calls: int, period: float):
        self.max_calls = max_calls
        self.period = period
        self.calls = 0
        self.start = time.time()

    def acquire(self):
        now = time.time()
        if now - self.start > self.period:
            self.start = now
            self.calls = 0
        if self.calls >= self.max_calls:
            sleep = self.period - (now - self.start)
            time.sleep(max(sleep, 0))
            self.start = time.time()
            self.calls = 0
        self.calls += 1

# ---------- プロバイダークライアント ----------
class ProviderClient:
    def __init__(self, name: str, endpoint: str, api_key: str):
        self.name = name
        self.endpoint = endpoint
        self.api_key = api_key

    def request(self, prompt: str) -> str:
        headers = {"Authorization": f"Bearer {self.api_key}"}
        payload = {"prompt": prompt, "max_tokens": 150}
        resp = requests.post(self.endpoint, json=payload, headers=headers)
        resp.raise_for_status()
        return resp.json()["choices"][0]["text"]

# ---------- フォールバックマネージャ ----------
class FallbackManager:
    def __init__(self, providers: List[ProviderClient], limiter: RateLimiter):
        self.providers = providers
        self.limiter = limiter

    def get_json(self, prompt: str) -> Dict[str, Any]:
        for provider in self.providers:
            try:
                self.limiter.acquire()
                raw = provider.request(prompt)
                data = json.loads(raw)
                validate(instance=data, schema=SCHEMA)  # スキーマ検証
                return data
            except (requests.HTTPError, ValidationError, json.JSONDecodeError) as e:
                print(f"[{provider.name}] 失敗: {e}")
                continue
        raise RuntimeError("全プロバイダーで失敗しました")

# ---------- 使用例 ----------
if __name__ == "__main__":
    providers = [
        ProviderClient("OpenAI", "https://api.openai.com/v1/chat/completions", "OPENAI_KEY"),
        ProviderClient("Anthropic", "https://api.anthropic.com/v1/messages", "ANTHROPIC_KEY")
    ]
    limiter = RateLimiter(max_calls=5, period=60)  # 1分に5回まで
    manager = FallbackManager(providers, limiter)

    prompt = "以下の情報をJSONで返してください: 名前、年齢、メールアドレス"
    result = manager.get_json(prompt)
    print("取得したJSON:", result)
```

> **ポイント**  
> * `RateLimiter` は単純なトークンバケット実装。  
> * `validate` でスキーマに合致しない場合は例外を投げ、次のプロバイダーへ。  
> * `fallback` は順序付きで行い、失敗時に自動で切替。

### TypeScript: フロントエンドでのフォールバック呼び出し

```ts
// ---------- TypeScript: フロントエンドの呼び出し ----------
import axios from 'axios';

interface Person {
  name: string;
  age?: number;
  email: string;
}

const providers = [
  { name: 'openai', url: 'https://api.openai.com/v1/chat/completions', key: process.env.OPENAI_KEY },
  { name: 'anthropic', url: 'https://api.anthropic.com/v1/messages', key: process.env.ANTHROPIC_KEY }
];

async function fetchPerson(prompt: string): Promise<Person> {
  for (const provider of providers) {
    try {
      const response = await axios.post(provider.url, {
        prompt,
        max_tokens: 150
      }, {
        headers: { Authorization: `Bearer ${provider.key}` }
      });

      const data: Person = response.data.choices[0].message.content;
      // ここで簡易スキーマチェック
      if (!data.name || !data.email) throw new Error('スキーマ

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
