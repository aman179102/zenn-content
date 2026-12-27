---
title: "LLMから確実にJSON構造化出力を引き出すフォールバック設計"
emoji: "🤖"
type: "tech"
topics: ["ai", "llm", "python", "agents", "api"]
published: true
---

## 背景と課題

近年、ChatGPTやClaude、Gemini などの **LLM（Large Language Model）** が多様なタスクに利用されるようになりました。  
しかし、実運用では以下のような問題が頻繁に発生します。

| 問題 | 具体例 |
|------|--------|
| **JSON構造化出力の不安定さ** | LLM が自由回答を返し、期待する JSON スキーマに合わないケース |
| **API レートリミット** | 連続リクエストで 429 エラーが発生し、処理が停止 |
| **プロバイダー依存** | 1 つの API が停止すると全体がダウン |
| **フォールバックの不透明性** | エラー時に何が返るかが不明確で、デバッグが困難 |

これらを解決するために、**JSON スキーマ検証**、**レートリミットに対する指数バックオフ**、そして **決定的フォールバック** を組み合わせたパイプラインを設計します。

## 解決アーキテクチャ

1. **マルチプロバイダー呼び出し**  
   - OpenAI、Anthropic、Google Gemini など複数の LLM を順に試す。  
   - それぞれのプロバイダーは同一プロンプトを受け取り、JSON 形式で回答するように指示。

2. **JSON スキーマ検証**  
   - 受信したレスポンスを **jsonschema** で検証。  
   - スキーマに合致しない場合は次のプロバイダーへフォワード。

3. **レートリミット対策**  
   - 429 エラーが返ったら **指数バックオフ**（`sleep(2^n)`）で再試行。  
   - 最大試行回数を設定し、失敗時は次のプロバイダーへ移行。

4. **決定的フォールバック**  
   - すべてのプロバイダーが失敗した場合、**ルールベース**で生成したデフォルト JSON を返す。  
   - 例：`{"status":"error","message":"LLM unavailable"}`

5. **ロギングとモニタリング**  
   - 成功/失敗、レートリミット発生回数、フォールバック使用回数をログに残す。  
   - Prometheus などでメトリクスを可視化。

以下に、Python と TypeScript で実装例を示します。

## 実装コード

### 1. Python 実装（LLM 呼び出し + JSON 検証 + フォールバック）

```python
import time
import json
import logging
from typing import List, Dict, Any
import openai
import anthropic
import jsonschema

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

# フォールバック JSON
DEFAULT_RESPONSE = {
    "name": "unknown",
    "age": 0,
    "email": "unknown@example.com"
}

# ロギング設定
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")

class LLMClient:
    def __init__(self, providers: List[str]):
        self.providers = providers

    def _call_provider(self, provider: str, prompt: str, max_retries: int = 3) -> Dict[str, Any]:
        """
        指定プロバイダーへリクエスト。429 なら指数バックオフで再試行。
        """
        for attempt in range(max_retries):
            try:
                if provider == "openai":
                    resp = openai.ChatCompletion.create(
                        model="gpt-4o-mini",
                        messages=[{"role": "user", "content": prompt}],
                        temperature=0.2,
                    )
                    text = resp["choices"][0]["message"]["content"]
                elif provider == "anthropic":
                    client = anthropic.Anthropic()
                    resp = client.messages.create(
                        model="claude-3-haiku-20240307",
                        max_tokens=512,
                        temperature=0.2,
                        messages=[{"role": "user", "content": prompt}],
                    )
                    text = resp.content[0].text
                else:
                    raise ValueError(f"Unsupported provider: {provider}")

                # JSON 文字列をパース
                data = json.loads(text)
                # スキーマ検証
                jsonschema.validate(instance=data, schema=SCHEMA)
                logging.info(f"[{provider}] 成功: {data}")
                return data

            except json.JSONDecodeError:
                logging.warning(f"[{provider}] JSON 解析失敗: {text}")
            except jsonschema.ValidationError as e:
                logging.warning(f"[{provider}] スキーマ不一致: {e.message}")
            except anthropic.error.RateLimitError:
                wait = 2 ** attempt
                logging.warning(f"[{provider}] 429 エラー。{wait}s 後に再試行")
                time.sleep(wait)
            except Exception as e:
                logging.error(f"[{provider}] その他エラー: {e}")

        logging.error(f"[{provider}] 最大試行回数に達しました。")
        return None

    def get_structured_output(self, prompt: str) -> Dict[str, Any]:
        """
        マルチプロバイダーで試行し、失敗時はフォールバックを返す。
        """

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
