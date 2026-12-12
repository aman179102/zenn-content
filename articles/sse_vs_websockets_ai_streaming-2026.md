---
title: "AIストリーミングUIにおけるSSEとWebSocketの使い分けと再接続戦略"
emoji: "🔌"
type: "tech"
topics: ["typescript", "websocket", "sse", "fastapi", "ai"]
published: true
---

## 背景と課題

近年、音声認識やテキスト生成などの AI サービスは、**リアルタイムストリーミング**を前提に設計されるケースが増えています。  
クライアント側の UI では、音声をリアルタイムで文字起こしした結果を即座に表示したり、音声合成の進捗を可視化したりする必要があります。  
このようなユースケースでは、サーバーからクライアントへ **一方向** のデータフロー（イベント）を高速に送ることが求められます。

しかし、単に「データを送る」だけではなく、以下のような課題も同時に解決しなければなりません。

| 課題 | 具体例 |
|------|--------|
| **バックプレッシャー** | クライアントが処理速度に追いつけない場合、サーバー側でデータが溜まる |
| **再接続戦略** | ネットワーク障害時に自動で再接続し、ストリームを継続する |
| **レイテンシ** | 低遅延でデータを受信したい |
| **プロトコルの選択** | SSE と WebSocket のどちらが適切かを判断する |

この記事では、**SSE（Server‑Sent Events）** と **WebSocket** の特性を比較し、AI ストリーミング UI での使い分けと、再接続戦略（指数バックオフ）を実装する方法を解説します。

---

## 解決アーキテクチャ

### 1. プロトコル選択の指針

| 特徴 | SSE | WebSocket |
|------|-----|-----------|
| **通信形態** | 一方向（サーバー→クライアント） | 双方向 |
| **ヘッダー** | `Content-Type: text/event-stream` | `Upgrade: websocket` |
| **再接続** | 自動再接続（`retry` ヘッダー） | 手動実装 |
| **バックプレッシャー** | `EventSource` が自動でフロー制御 | `WebSocket` で `ping/pong` で確認 |
| **実装の簡易さ** | ブラウザ標準で簡単 | ライブラリが必要 |

- **音声認識結果の文字起こし** など、サーバーからクライアントへ **一方向** のデータを高速に送る場合は **SSE** が最適です。  
- **双方向の対話**（例：ユーザーが音声を送信し、サーバーが応答）や **低レイテンシ** が必要な場合は **WebSocket** を選択します。

### 2. バックプレッシャー対策

- **SSE**: `EventSource` は自動でフロー制御を行います。サーバー側で `flush()` を頻繁に呼び、クライアントが受信できるタイミングでデータを送ります。  
- **WebSocket**: `ping/pong` を使ってクライアントの応答性を確認し、サーバー側で `send()` を制御します。`socket.send()` の戻り値や `readyState` を監視します。

### 3. 再接続戦略（指数バックオフ）

再接続は **指数バックオフ**（exponential backoff）を採用し、サーバーに過負荷をかけないようにします。  
基本的なアルゴリズムは次の通りです。

1. `retryDelay = baseDelay * 2^attempt`  
2. `retryDelay` は上限（例：30秒）でクリップ  
3. `attempt` をインクリメントし、再接続を試みる  

SSE では `retry` ヘッダーで再接続時間を指定できますが、WebSocket ではクライアント側で実装する必要があります。

---

## 実装コード

### 1. Python（FastAPI）での SSE サーバー

```python
# server.py
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
import asyncio
import json

app = FastAPI()

async def event_generator():
    """
    AI からのストリーミングデータを生成するジェネレーター。
    ここではダミーの音声認識結果を送信。
    """
    for i in range(10):
        # 1 秒ごとにデータを送信
        await asyncio.sleep(1)
        data = {"index": i, "text": f"音声認識結果 {i}"}
        # SSE フォーマット: data: <json>\n\n
        yield f"data: {json.dumps(data)}\n\n"

@app.get("/stream")
async def stream(request: Request):
    """
    SSE エンドポイント。クライアントが切断したら停止。
    """
    async def generator():
        async for chunk in event_generator():
            # クライアントが切断しているか確認
            if await request.is_disconnected():
                break
            yield chunk

    # SSE 用のヘッダー
    headers = {
        "Cache-Control": "no-cache",
        "Content-Type": "text/event-stream",
        "Connection": "keep-alive",
        # 失敗時に 3 秒後に再接続を試みる
        "Retry-After": "3000"
    }
    return StreamingResponse(generator(), headers=headers)
```

- `event_generator` は AI の推論結果を 1 秒ごとに送信します。  
- `Retry-After` ヘッダーで **SSE** の自動再接続時間を指定しています。  
- クライアント側は `EventSource` を使って接続します。

### 2. TypeScript（React）での SSE クライアント + 再接続戦略

```tsx
// StreamClient.tsx
import React, { useEffect, useState } from 'react';

interface RecognitionResult {
  index: number;
  text: string;
}

const StreamClient: React.FC = () => {
  const [results, setResults] = useState<RecognitionResult[]>([]);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    let eventSource: EventSource | null = null;
    let retryAttempt = 0;
    const baseDelay = 1000; // 1 秒

    const connect = () => {
      // SSE エンドポイントに接続
      eventSource = new EventSource('/stream');

      eventSource.onmessage = (e) => {
        const data: RecognitionResult = JSON.parse(e.data);
        setResults((prev) => [...prev, data]);
      };

      eventSource.onerror = () => {
        eventSource?.close();
        // 指数バックオフで再接続
        const delay = Math.min(baseDelay * 2 ** retryAttempt, 30000);
        setTimeout(() => {
          retryAttempt += 1;
          connect();
        }, delay);
      };

      eventSource.onopen = () => {
        // 接続成功時にリセット
        retryAttempt = 0;
        setError(null);
      };
    };

    connect();

    return () => {
      eventSource

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
