---
title: "AIストリーミングUI: SSE vs WebSocket の使い分けと再接続戦略"
emoji: "🔌"
type: "tech"
topics: ["typescript", "websocket", "sse", "fastapi", "ai"]
published: true
---

## 背景と課題

AI 生成音声やテキストをリアルタイムで UI に反映させる場合、サーバーからクライアントへ継続的にデータを送る必要があります。  
代表的な技術として **Server‑Sent Events (SSE)** と **WebSocket** が挙げられますが、どちらを選択すべきかはケースバイケースです。  
また、ネットワーク障害やサーバー負荷が高まった際に **再接続戦略** をどう設計するかも重要です。  
本記事では、実際に AI ストリーミング UI を構築した経験を踏まえ、SSE と WebSocket の特徴、バックプレッシャー対策、そして指数関数的バックオフを用いた再接続ロジックを比較しながら解説します。

## 解決アーキテクチャ

| 項目 | SSE | WebSocket |
|------|-----|-----------|
| **通信方向** | サーバー→クライアント (単方向) | 双方向 |
| **プロトコル** | HTTP/1.1 | TCP (WebSocket) |
| **データ形式** | テキスト (JSON など) | テキスト/バイナリ |
| **再接続** | 自動 (EventSource の `reconnect` で制御可能) | 手動実装 |
| **バックプレッシャー** | 低い (サーバー側でキュー管理が必要) | 高い (フロー制御が可能) |
| **実装の簡易さ** | 低コスト (ブラウザ内蔵) | 多少複雑 (ライブラリが必要) |

### 使い分けの指針

| 目的 | 推奨技術 |
|------|----------|
| **単方向のテキスト/音声ストリーム** | SSE（音声はテキストに変換して送るか、別途 WebSocket でバイナリ送信） |
| **双方向の対話** | WebSocket |
| **低レイテンシかつ簡易実装** | SSE |
| **大量データ・バイナリ** | WebSocket |
| **バックプレッシャーを細かく制御したい** | WebSocket |

## 実装コード

### 1. Python (FastAPI) での SSE サーバー

```python
# server.py
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
import asyncio
import json

app = FastAPI()

async def event_generator():
    """
    AI 生成テキストを逐次送信するジェネレータ
    """
    for i in range(10):
        # ここで AI モデルからの出力を取得
        data = {"index": i, "text": f"生成テキスト {i}"}
        # SSE フォーマット: data: <json>\n\n
        yield f"data: {json.dumps(data)}\n\n"
        await asyncio.sleep(0.5)  # 生成速度をシミュレート

@app.get("/stream")
async def stream(request: Request):
    """
    クライアントが切断したらストリームを停止する
    """
    async def generator():
        async for event in event_generator():
            if await request.is_disconnected():
                break
            yield event

    return StreamingResponse(generator(), media_type="text/event-stream")
```

> **ポイント**  
> * `StreamingResponse` で `text/event-stream` を返すだけで SSE が有効になる。  
> * `request.is_disconnected()` でクライアント切断を検知し、不要な処理を停止できる。  
> * バックプレッシャー対策として、`event_generator` 内でキューサイズを監視し、必要に応じて `await asyncio.sleep()` でスロットリングする。

### 2. TypeScript での SSE クライアント

```typescript
// sseClient.ts
const eventSource = new EventSource("/stream");

// SSE は自動再接続が組み込まれているが、
// 再接続間隔を制御したい場合は `EventSource` の `onerror` を利用
eventSource.onerror = (err) => {
  console.warn("SSE error:", err);
  // ここで再接続を手動制御したい場合は `eventSource.close()` して
  // 再度 EventSource を生成するロジックを実装
};

eventSource.onmessage = (e) => {
  const data = JSON.parse(e.data);
  console.log("Received:", data);
  // UI に反映
};
```

> **ポイント**  
> * `EventSource` はブラウザが自動で再接続を行うが、`onerror` で失敗時の処理を追加できる。  
> * 再接続間隔を制御したい場合は `eventSource.close()` で切断し、`setTimeout` で遅延後に再生成する。

### 3. TypeScript での WebSocket クライアント（指数関数的バックオフ付き）

```typescript
// wsClient.ts
interface WSOptions {
  url: string;
  maxRetries?: number;   // 最大再接続回数
  baseDelay?: number;    // 初期遅延(ms)
  maxDelay?: number;     // 最大遅延(ms)
}

export class ReconnectingWebSocket {
  private socket: WebSocket | null = null;
  private options: WSOptions;
  private retryCount = 0;

  constructor(options: WSOptions) {
    this.options = options;
    this.connect();
  }

  private connect() {
    this.socket = new WebSocket(this.options.url);

    this.socket.onopen = () => {
      console.log("WebSocket connected");
      this.retryCount = 0; // 成功したらリトライカウントリセット
    };

    this.socket.onmessage = (e) => {
      console.log("WS message:", e.data);
      // UI 更新ロジック
    };

    this.socket.onerror = (e) => {
      console.error("WS error:", e);
    };

    this.socket.onclose = () => {
      console.warn("WebSocket closed");
      this.scheduleReconnect();
    };
  }

  private scheduleReconnect() {
    if (this.retryCount >= (this.options.maxRetries ?? 10)) {
      console.error("Max retries reached. Giving up.");
      return;
    }

    const delay = Math.min(
      (this.options.baseDelay ?? 500) * Math.pow(2, this.retryCount),
      this.options

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
