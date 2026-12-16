---
title: "SSE vs WebSocket: AIストリーミングUIでの使い分けと再接続戦略"
emoji: "🔌"
type: "tech"
topics: ["typescript", "websocket", "sse", "fastapi", "ai"]
published: true
---

## 背景と課題

AI音声合成やテキスト生成をリアルタイムで UI に反映させる場合、**Server‑Sent Events (SSE)** と **WebSocket** のどちらを選択するかが重要です。  
- **SSE** は単方向（サーバ→クライアント）で、HTTP/1.1 のまま実装できるため導入が簡単です。  
- **WebSocket** は双方向通信が可能で、低レイテンシとフロー制御（backpressure）を実装しやすい点が魅力です。

しかし、実際に AI からのストリーミングを UI に渡す際には、以下の課題が発生します。

| 課題 | SSE の制限 | WebSocket のメリット |
|------|------------|---------------------|
| **レイテンシ** | HTTP ヘッダーのオーバーヘッドが大きい | TCP のフロー制御で高速 |
| **Backpressure** | 受信側が処理遅延するとサーバ側で制御が難しい | `windowSize` などで制御可能 |
| **再接続** | `EventSource` の自動再接続は簡易的 | `reconnect` ロジックを自由に実装 |
| **データ形式** | テキストベース（JSON 文字列） | バイナリも扱える（音声データ） |

このように、用途に応じて使い分けることが重要です。以下では、実際に AI ストリーミング UI を構築する際のアーキテクチャと再接続戦略を解説します。

## 解決アーキテクチャ

### 1. アーキテクチャ全体像

```
┌───────────────┐
│  AI モデル   │  ← 生成済み音声/テキストデータ
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  ストリーミングサーバ │  (FastAPI + SSE / WebSocket)
└───────┬───────┘
        │
        ▼
┌───────────────┐
│  フロントエンド │  (React + TypeScript)
└───────────────┘
```

- **FastAPI** でエンドポイントを用意し、`SSE` と `WebSocket` の両方を提供します。  
- クライアントは **SSE** を音声ストリームに、**WebSocket** をテキストチャットに使用するケースを想定します。  
- 再接続は **exponential backoff** を採用し、サーバ側で `retry` ヘッダーを設定します。

### 2. Backpressure の実装

- **SSE** では `EventSource` が自動で再接続しますが、サーバ側で `Content-Type: text/event-stream` を送る際に `flush()` を頻繁に呼び、クライアント側で `onmessage` を速やかに処理するようにします。  
- **WebSocket** では `socket.send()` の前に `socket.bufferedAmount` を確認し、一定量以上なら `await` で待機します。これにより、クライアントが処理遅延している場合にサーバ側がデータを送る速度を抑制できます。

### 3. 再接続戦略

| 再接続戦略 | SSE | WebSocket |
|------------|-----|-----------|
| **自動再接続** | `EventSource` が自動で再接続 | `socket.onclose` で自動再接続ロジックを実装 |
| **バックオフ** | `retry` ヘッダーで秒数を指定 | `setTimeout` で指数関数的に増加 |
| **最大試行回数** | `retry` ヘッダーで設定 | カウンタで制御 |

## 実装コード

### 1. FastAPI サーバ（Python）

```python
# server.py
from fastapi import FastAPI, WebSocket, Request
from fastapi.responses import StreamingResponse
import asyncio
import json

app = FastAPI()

# ---------------- SSE エンドポイント ----------------
async def sse_generator():
    # 例: AI が音声データを 0.5 秒ごとに生成
    for i in range(10):
        data = {"audio_chunk": f"chunk_{i}".encode().hex()}
        yield f"data: {json.dumps(data)}\n\n"
        await asyncio.sleep(0.5)

@app.get("/stream/audio")
async def stream_audio(request: Request):
    # SSE の retry ヘッダーで再接続秒数を指定
    return StreamingResponse(
        sse_generator(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "Connection": "keep-alive", "Retry-After": "3"}
    )

# ---------------- WebSocket エンドポイント ----------------
@app.websocket("/ws/chat")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    try:
        while True:
            # AI からテキストを生成
            message = {"text": "Hello from AI"}
            await websocket.send_json(message)
            await asyncio.sleep(1)
    except Exception as e:
        print(f"WebSocket closed: {e}")
```

> **ポイント**  
> - SSE では `StreamingResponse` を使い、`Retry-After` ヘッダーで再接続秒数を制御。  
> - WebSocket では `bufferedAmount` をクライアント側で確認し、必要に応じて送信速度を調整します。

### 2. フロントエンド（TypeScript + React）

```tsx
// AudioStream.tsx
import React, { useEffect, useRef } from 'react';

export const AudioStream: React.FC = () => {
  const audioRef = useRef<HTMLAudioElement>(null);

  useEffect(() => {
    // SSE で音声ストリームを受信
    const source = new EventSource('/stream/audio');
    source

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
