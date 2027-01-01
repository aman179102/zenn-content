---
title: "AIストリーミングUIにおけるSSEとWebSocketの使い分けと再接続戦略"
emoji: "🔌"
type: "tech"
topics: ["typescript", "websocket", "sse", "fastapi", "ai"]
published: true
---

## 背景と課題

近年、AI音声合成やリアルタイムテキスト生成をブラウザ上で表示するケースが増えています。  
その際に重要になるのは「ストリーミングのレイテンシ」と「再接続の安定性」です。  
サーバー側は音声波形やテキストを順次送信し、クライアント側は受信したデータを即座に描画します。  

しかし、実装に選ぶプロトコル（SSE vs WebSocket）や再接続戦略を誤ると、  
* 受信側でデータが途切れる  
* ネットワークが不安定な環境で頻繁に切断される  
* サーバーに過剰な負荷がかかる（backpressure が無視される）  

という問題が発生します。  
本稿では、実際にAIストリーミングUIを構築する際に直面する課題と、  
SSE と WebSocket の使い分け、さらに再接続戦略（exponential backoff）を実装する方法を解説します。

## 解決アーキテクチャ

| 要件 | SSE | WebSocket |
|------|-----|-----------|
| **単方向通信** | ◎（サーバー→クライアント） | ×（双方向） |
| **HTTPベース** | ◎（既存のHTTPSで動作） | ×（TCP接続） |
| **Backpressure** | △（`Content-Length` を使わないため、クライアントが遅いとデータが溜まる） | ◎（`ping/pong` でフロー制御） |
| **再接続** | 自動（ブラウザが再接続） | 手動実装必要 |
| **実装の簡易さ** | ◎ | △ |
| **ブラウザ互換性** | ◎ | △（古いブラウザでのサポートが限定的） |

### 使い分けのポイント

1. **音声合成のストリーミング**  
   * 音声はバイナリデータで、連続的に送る必要がある。  
   * SSE では `text/event-stream` で送ると文字列化が必要になるため、  
     WebSocket で `ArrayBuffer` を送るほうが効率的。  

2. **テキスト生成のストリーミング**  
   * 文字列データで十分。  
   * SSE で `data: <text>` と送るだけで、ブラウザ側は `EventSource` で受信できる。  

3. **バックプレッシャーが重要**  
   * クライアントが描画に時間がかかる場合、WebSocket の `ping/pong` でフロー制御が可能。  
   * SSE ではサーバー側で `await asyncio.sleep()` で送信間隔を調整する必要がある。  

4. **再接続戦略**  
   * SSE はブラウザが自動で再接続するが、再接続時に `Last-Event-ID` を送ることで欠損分を補完できる。  
   * WebSocket は自前で再接続ロジックを実装し、exponential backoff を採用する。  

## 実装コード

### 1. Python（FastAPI）での SSE サーバー

```python
# server.py
import asyncio
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

app = FastAPI()

async def event_generator():
    """
    AI テキスト生成をストリーミングするジェネレータ
    ここでは簡易的に 1 秒ごとに文字列を送信
    """
    for i in range(1, 11):
        # backpressure を考慮してクライアントが受信できるように sleep
        await asyncio.sleep(1)
        yield f"data: {i}\n\n"

@app.get("/stream")
async def stream(request: Request):
    """
    SSE エンドポイント
    - Content-Type: text/event-stream
    - Keep-Alive: 60
    """
    return StreamingResponse(event_generator(),
                             media_type="text/event-stream",
                             headers={"Cache-Control": "no-cache",
                                      "Connection": "keep-alive"})

```

> **ポイント**  
> * `StreamingResponse` で非同期ジェネレータを返すことで、  
>   サーバー側で backpressure を制御できる。  
> * `await asyncio.sleep()` はクライアントが描画に時間を要する場合に有効。

### 2. TypeScript（React）での SSE クライアント

```tsx
// SSEClient.tsx
import React, { useEffect, useState } from 'react';

const SSEClient: React.FC = () => {
  const [messages, setMessages] = useState<string[]>([]);

  useEffect(() => {
    const eventSource = new EventSource('/stream');

    eventSource.onmessage = (e) => {
      // SSE で受信したデータは e.data に格納
      setMessages((prev) => [...prev, e.data]);
    };

    eventSource.onerror = (err) => {
      console.error('SSE error:', err);
      eventSource.close();
    };

    // クリーンアップ
    return () => eventSource.close();
  }, []);

  return (
    <div>
      <h3>リアルタイムテキストストリーム</h3>
      <ul>
        {messages.map((msg, idx) => (
          <li key={idx}>{msg}</li>
        ))}
      </ul>
    </div>
  );
};

export default SSEClient;
```

> **ポイント**  
> * `EventSource` はブラウザが自動で再接続を行う。  
> * `onerror` でエラーを検知し、必要に応じて `close()` でリソースを解放。

### 3. TypeScript（React）での WebSocket クライアント（再接続＋exponential backoff）

```tsx
// WebSocketClient.tsx
import React, { useEffect, useRef, useState } from 'react';

const MAX_RETRY = 5;          // 最大再接続回数
const BASE_DELAY_MS = 500;    // 基本遅延時間

const WebSocketClient: React.FC = () => {
  const [messages, setMessages] = useState<string[]>([]);
  const wsRef = useRef<WebSocket | null>(null);
  const retryCountRef = useRef(0);

  const connect = () => {

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
