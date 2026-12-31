---
title: "LLMで確実にJSON出力を得るフォールバック設計"
emoji: "🤖"
type: "tech"
topics: ["ai", "llm", "python", "agents", "api"]
published: true
---

## 背景と課題

近年、LLM（Large Language Model）を活用したデータ生成や自動化は急速に広がっています。  
しかし、実際に **JSON 形式で構造化データを取得** する際には、以下のような問題が頻繁に発生します。

| 問題点 | 具体例 |
|--------|--------|
| **非構造化応答** | モデルが自由形式の文章を返し、JSON へ変換できない |
| **API レートリミット** | 同一プロバイダーに大量リクエストを投げると 429 エラーが頻発 |
| **プロバイダー単一依存** | 1 つのサービスが停止すると全体がダウン |
| **スキーマ不一致** | 期待するフィールドが欠落・型不一致になる |

これらを解決するには、**多プロバイダー連携** と **JSON スキーマ検証**、さらに **レートリミットに対するバックオフ** と **決定的フォールバック** を組み合わせた設計が必要です。

## 解決アーキテクチャ

以下の構成で実装を行います。

```
┌─────────────────────┐
│ ① リクエスト送信層   │
│   - 複数プロバイダー  │
│   - レートリミット対策 │
└───────┬──────────────┘
        │
        ▼
┌─────────────────────┐
│ ② 応答受信層        │
│   - JSON スキーマ検証 │
│   - 失敗時フォールバック │
└───────┬──────────────┘
        │
        ▼
┌─────────────────────┐
│ ③ アプリケーション層 │
│   - 生成データ利用   │
└─────────────────────┘
```

### 主要コンポーネント

| コンポーネント | 役割 | 実装ポイント |
|----------------|------|--------------|
| **ProviderManager** | 複数プロバイダーを順に試す | `retry` デコレータ、`asyncio` |
| **RateLimiter** | レートリミットを監視 | `asyncio.Semaphore` + `backoff` |
| **SchemaValidator** | JSON スキーマ検証 | `pydantic` / `jsonschema` |
| **FallbackHandler** | 失敗時に別プロバイダーへ切り替え | 例外ハンドリング + 再試行 |

## 実装コード

### 1. Python での ProviderManager と SchemaValidator

```python
# provider_manager.py
import asyncio
import json
import httpx
from typing import List, Dict, Any
from pydantic import BaseModel, ValidationError
from backoff import expo, on_exception

# JSON スキーマを Pydantic で定義
class WeatherResponse(BaseModel):
    temperature: float
    humidity: int
    description: str

# プロバイダー情報
PROVIDERS = [
    {"name": "openai", "url": "https://api.openai.com/v1/chat/completions"},
    {"name": "anthropic", "url": "https://api.anthropic.com/v1/messages"},
    {"name": "azure", "url": "https://YOUR_AZURE_ENDPOINT/openai/deployments/gpt-35-turbo/chat/completions"},
]

class ProviderManager:
    def __init__(self, providers: List[Dict[str, str]]):
        self.providers = providers
        self.client = httpx.AsyncClient(timeout=10.0)

    @on_exception(expo, httpx.HTTPStatusError, max_tries=3)
    async def _request(self, provider: Dict[str, str], payload: Dict[str, Any]) -> Dict[str, Any]:
        """単一プロバイダーへのリクエスト。レートリミット 429 に対して指数バックオフ。"""
        headers = {"Content-Type": "application/json"}
        if provider["name"] == "openai":
            headers["Authorization"] = f"Bearer {OPENAI_API_KEY}"
        elif provider["name"] == "anthropic":
            headers["x-api-key"] = ANTHROPIC_API_KEY
        elif provider["name"] == "azure":
            headers["api-key"] = AZURE_API_KEY

        resp = await self.client.post(provider["url"], headers=headers, json=payload)
        resp.raise_for_status()
        return resp.json()

    async def get_weather(self, location: str) -> WeatherResponse:
        """複数プロバイダーを順に試し、JSON スキーマに合致する応答を返す。"""
        payload = {
            "model": "gpt-3.5-turbo",
            "messages": [
                {"role": "user", "content": f"Tell me the weather in {location} in JSON format."}
            ],
            "temperature": 0,
        }

        for provider in self.providers:
            try:
                raw = await self._request(provider, payload)
                # まずは raw の中から JSON を抽出
                # 例: "Here is the JSON: {\"temperature\": 23.5, ...}"
                json_text = self._extract_json(raw)
                data = WeatherResponse.parse_raw(json_text)
                return data
            except (httpx.HTTPStatusError, ValidationError, ValueError) as e:
                print(f"[{provider['name']}] 失敗: {e}")
                continue

        raise RuntimeError("全プロバイダーで失敗しました")

    @staticmethod
    def _extract_json(raw: Dict[str, Any]) -> str:
        """LLM の応答から JSON 部分を抽出するユーティリティ。"""
        content = raw.get("choices", [{}])[0].get("message", {}).get("content", "")
        # 正規表現で {} で囲まれた部分を取得
        import re
        match = re.search(r"\{.*\}", content, re.DOTALL)
        if not match:
            raise ValueError("JSON が見つかりません")
        return match.group(0)

# 実行例
async def main():
    manager = ProviderManager(PROVIDERS)
    weather = await manager.get_weather("Tokyo")
    print(weather.json(indent=2))

if __name__ == "__main__":
    asyncio.run(main())
```

#### ポイント

- `backoff` の `expo` デコレータで 429 などのレートリミットに対して指数

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
