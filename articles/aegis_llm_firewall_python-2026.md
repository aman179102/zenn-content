---
title: "Python × FastAPI で作る OpenAI 互換 LLM ファイアウォール＆PII自動マスキングプロキシ「AegisLLM」"
emoji: "🛡️"
type: "tech"
topics: ["python", "fastapi", "llm", "security", "openai"]
published: true
---

## はじめに

本番環境で LLM（OpenAI / Gemini / Ollama など）を運用する際、エンジニアリングチームが直面する課題は大きく3つあります。

1. **プロンプト経由の機密情報・PII漏洩**：APIキー、JWT、メールアドレス、電話番号、クレジットカード番号などがそのまま外部APIへ送信されるリスク
2. **プロンプトインジェクション攻撃**：ユーザー入力やRAGコンテキストを介したシステムプロンプトの乗っ取りや設定情報の抽出
3. **テナント別のトークン課金・レート制御の欠如**：単一チームやリトライループによる予期せぬAPIコスト急増

これらを外部SaaSに頼らず自社VPC内で完結させるため、MITライセンスのオープンソースゲートウェイ **[AegisLLM](https://github.com/aman179102/aegis-llm)** を開発しました。

## アーキテクチャと主な機能

AegisLLM は `POST /v1/chat/completions`（SSEストリーミング `stream: true` 対応）を実装したドロップイン互換プロキシです。既存の OpenAI SDK の `base_url` を1行変更するだけで導入できます。

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8080/v1",
    api_key="placeholder",
    default_headers={"X-Aegis-Tenant": "payments-team"},
)

resp = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "user@example.com 宛に要約を作成して"}],
)
```

### 実装されている4つの防御レイヤー

1. **Sliding-Window RPM レート制限**：`X-Aegis-Tenant` ごとに1分間のリクエスト上限を制御し、超過時は `429` と `Retry-After` ヘッダを返却
2. **SQLite ベースのテナント別 USD 予算ゲート**：トークン消費量からコストを算出し、上限超過時に自動遮断
3. **プロンプトインジェクション・ファイアウォール (`INJ-001`〜`INJ-005`)**：命令上書きやシステムプロンプト抽出パターンを検知して `403` でブロック（`block` / `audit` / `off` 切替可能）
4. **13種類のPII・シークレット自動マスキング**：OpenAI / AWS / GitHub / Google / Slack キー、JWT、PEM秘密鍵、メール、電話番号、Luhnチェック付きクレジットカード番号などを外部送信前に置換

## クイックスタート（PyPI / CLI）

PyPI から `aegis-llm-proxy` としてインストールでき、APIキー不要の `--mock` モードや CI 向けの `scan` コマンドも備えています。

```bash
pip install aegis-llm-proxy
aegis-llm serve --mock --port 8080
```

また、`GET /` でリアルタイム監査ログ・テナント別予算バーを確認できるダッシュボード、`GET /metrics` で Prometheus 互換メトリクスも標準提供しています。

---

### リンク・著者について

- **GitHub**: [aman179102/aegis-llm](https://github.com/aman179102/aegis-llm)
- **PyPI**: `pip install aegis-llm-proxy`
- **Author**: Aman Kumar (`@aman179102`) — [Portfolio](https://aman179102.netlify.app/) / [FAQ](https://aman179102.netlify.app/faq.html)
