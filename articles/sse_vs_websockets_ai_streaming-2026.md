---
title: "AIストリーミングUIにおけるSSEとWebSocketの使い分けと再接続戦略"
emoji: "🔌"
type: "tech"
topics: ["typescript", "websocket", "sse", "fastapi", "ai"]
published: true
---

## 背景と課題
近年、AI音声合成やテキスト生成をリアルタイムでブラウザに表示するアプリケーションが増えています。  
その際に重要になるのは「データの遅延を最小化しつつ、サーバー側の負荷を抑える」ことです。  
SSE（Server‑Sent Events）とWebSocketはどちらも一方向・双方向のストリーミングに使えますが、  
実装の難易度、バックプレッシャー対策、再接続戦略に大きな違いがあります。  
本稿では、実際のAI音声/テキストストリーミングを想定し、SSEとWebSocketの使い分けと、  
再接続時の指数バックオフ（exponential backoff）を実装するベストプラクティスを紹介します。

## 解決アーキテクチャ
|  | SSE | WebSocket |
|---|---|---|
| **通信方向** | 一方向（サーバ→クライアント） | 双方向 |
| **プロトコル** | HTTP/1.1 | TCP（WebSocket） |
| **ヘッダー** | `Content-Type: text/event-stream` | `Sec-WebSocket-Key` など |
| **バックプレッシャー** | ブラウザが自動でフロー制御（`EventSource`は内部で `readableStream` を使用） | アプリ側で `window.setTimeout` で `send` を制御 |
| **再接続** | `EventSource` は自動再接続（`retry` ヘッダーで制御） | 手動で `WebSocket` を再生成し、指数バックオフを実装 |
| **実装の複雑さ** | 低 | 中〜高 |
| **推奨ケース** | AI音声/テキストの単方向ストリーミング | 低レイテンシの双方向対話（チャットボット） |

### 再接続戦略
1. **指数バックオフ**  
   `delay = base * 2^attempt`（最大 `maxDelay` で制限）  
2. **ジッター**（乱数）  
   `delay = delay * (0.5 + Math.random())`  
3. **最大試行回数**  
   `maxAttempts` を設定し、失敗時はユーザーへ通知

## 実装コード

### 1. Python（FastAPI）でのSSEサーバー

```python
# server.py
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
import asyncio
import json

app = FastAPI()

async def event_generator():
    """AIからの音声/テキストデータを逐次送信するジェネレータ"""
    for i in range(10):
        # ここでAIモデルからの出力を取得
        data = {"index": i, "text": f"Sample text {i}"}
        yield f"data: {json.dumps(data)}\n\n"
        await asyncio.sleep(0.5)  # 生成間隔

@app.get("/stream")
async def stream(request: Request):
    """
    SSE エンドポイント
    - `EventSource` は自動で再接続を試みる
    - `retry` ヘッダーで再接続遅延を指定
    """
    headers = {
        "Cache-Control": "no-cache",
        "Content-Type": "text/event-stream",
        "Connection": "keep-alive",
        "Access-Control-Allow-Origin": "*",
        "retry": "3000"  # 3秒後に再接続
    }
    return StreamingResponse(event_generator(), media_type="text/event-stream", headers=headers)
```

### 2. TypeScript（React）でのSSEクライアント

```tsx
// SSEClient.tsx
import React, { useEffect, useState } from 'react';

interface AIEvent {
  index: number;
  text: string;
}

export const SSEClient: React.FC = () => {
  const [events, setEvents] = useState<AIEvent[]>([]);

  useEffect(() => {
    const source = new EventSource('/stream');

    source.onmessage = (e) => {
      const data: AIEvent = JSON.parse(e.data);
      setEvents(prev => [...prev, data]); // 受信データを追加
    };

    source.onerror = (err) => {
      console.error('SSE error', err);
      source.close(); // エラー時は手動で閉じる
    };

    return () => source.close(); // コンポーネントアンマウント時にクリーンアップ
  }, []);

  return (
    <div>
      <h3>リアルタイム AI ストリーミング</h3>
      <ul>
        {events.map(e => (
          <li key={e.index}>{e.text}</li>
        ))}
      </ul>
    </div>
  );
};
```

### 3. TypeScript（React）でのWebSocketクライアント（指数バックオフ付き）

```tsx
// WebSocketClient.tsx
import React, { useEffect, useRef, useState } from 'react';

const WS_URL = 'wss://example.com/ai';

const MAX_RETRY = 10;
const BASE_DELAY = 1000; // 1秒

export const WebSocketClient: React.FC = () => {
  const wsRef = useRef<WebSocket | null>(null);
  const [messages, setMessages] = useState<string[]>([]);
  const [retryCount, setRetryCount] = useState(0);

  const connect = () => {
    wsRef.current = new WebSocket(WS_URL);

    wsRef.current.onopen = () => {
      console.log('WebSocket connected');
      setRetryCount(0); // 成功時はリセット
    };

    wsRef.current.onmessage = (e) => {
      setMessages(prev => [...prev, e.data]); // 受信メッセージを追加
    };

    wsRef.current.onerror = (err) => {
      console.error('WebSocket error', err);
    };

    wsRef.current.onclose = () => {
      if (retryCount < MAX_RETRY) {
        const delay = Math.min(BASE_DELAY * 2 ** retryCount, 30000);
        const jitter = delay * (0.5 + Math.random());
        console.log(`Reconnecting in ${jitter} ms`);
        setTimeout(() => {
          setRetryCount(prev => prev + 1);
          connect();
        }, jitter);
      } else {
        console.warn('Max retry attempts reached');
      }
    };
  };

  useEffect(() => {
    connect();
    return () => wsRef.current?.close();
  }, []);

  return

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
