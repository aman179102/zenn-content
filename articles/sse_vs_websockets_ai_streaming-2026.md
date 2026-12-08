---
title: "AIストリーミングUIにおけるSSEとWebSocketの使い分けと再接続戦略"
emoji: "🔌"
type: "tech"
topics: ["typescript", "websocket", "sse", "fastapi", "ai"]
published: true
---

## 背景と課題

近年、AI音声合成やテキスト生成をブラウザ上でリアルタイムに表示するアプリケーションが増えてきました。  
サーバーからクライアントへ一方向にデータを流すだけなら **Server‑Sent Events (SSE)** がシンプルで十分ですが、双方向通信や低レイテンシが要求されるケースでは **WebSocket** が主流です。  

しかし、実際に選択する際に直面する課題は以下の通りです。

| 課題 | SSE | WebSocket |
|------|-----|-----------|
| **接続確立のオーバーヘッド** | HTTP/1.1 で確立 → 低負荷 | TCP/TLS で確立 → 高負荷 |
| **バックプレッシャー** | ブラウザ側で自動制御 | アプリ側で実装が必要 |
| **再接続戦略** | ブラウザが自動再接続 | 失敗時に自前で実装 |
| **双方向通信** | できない | 可能 |

AIストリーミングUIでは「音声データをリアルタイムに再生しつつ、テキストを逐次表示」するという「一方向＋双方向」の要件が多く、SSE と WebSocket をどのように組み合わせるかが鍵となります。

## 解決アーキテクチャ

### 1. 役割分担

| コンポーネント | 役割 |
|----------------|------|
| **SSE エンドポイント** | テキスト生成結果を逐次送信（単方向） |
| **WebSocket エンドポイント** | 音声データのストリーミング、コントロールメッセージ（再生/停止） |
| **クライアント** | SSE でテキストを受信し、WebSocket で音声を再生 |

- **SSE** は「テキストのみ」を扱うため、HTTP のヘッダーをそのまま利用でき、サーバー側の実装が簡単です。  
- **WebSocket** は音声データをバイナリで送るため、レイテンシが低く、再生制御も容易です。

### 2. バックプレッシャー制御

- SSE はブラウザが自動で **backpressure** を検知し、`EventSource` の `onerror` を通じて通知します。  
- WebSocket では `socket.bufferedAmount` を監視し、バッファが一定サイズを超えたら `pause` を送信してサーバー側にフロー制御を要求します。

### 3. 再接続戦略（Exponential Backoff）

- SSE はブラウザが自動再接続しますが、失敗時に `retry` 属性を動的に変更し、**exponential backoff** を実装します。  
- WebSocket は `onclose` で再接続を試み、失敗時は `setTimeout` で指数関数的に待機時間を増やします。  
- さらに、**Jitter**（ランダム化）を加えることで、複数クライアントが同時に再接続することを防ぎます。

## 実装コード

### 1. SSE エンドポイント（Python + FastAPI）

```python
# server/sse.py
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
import asyncio
import json

app = FastAPI()

async def event_generator():
    """テキスト生成を逐次送信するジェネレータ"""
    for i in range(10):
        # ここで実際のAIモデルからテキストを取得
        chunk = f"Chunk {i}"
        data = json.dumps({"text": chunk})
        # SSE フォーマット: data: <payload>\n\n
        yield f"data: {data}\n\n"
        await asyncio.sleep(0.5)  # 生成間隔

@app.get("/sse")
async def sse_endpoint(request: Request):
    """SSE エンドポイント"""
    async def streamer():
        async for event in event_generator():
            # クライアントが切断したら停止
            if await request.is_disconnected():
                break
            yield event
    return StreamingResponse(
        streamer(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache"},
    )
```

> **ポイント**  
> - `StreamingResponse` を使うことで、非同期にデータを流せます。  
> - `request.is_disconnected()` でクライアント切断を検知し、不要な処理を止めます。

### 2. WebSocket エンドポイント（TypeScript + NestJS）

```ts
// src/websocket/websocket.gateway.ts
import {
  WebSocketGateway,
  WebSocketServer,
  SubscribeMessage,
  OnGatewayConnection,
  OnGatewayDisconnect,
} from '@nestjs/websockets';
import { Server, Socket } from 'socket.io';

@WebSocketGateway({ namespace: '/audio' })
export class AudioGateway implements OnGatewayConnection, OnGatewayDisconnect {
  @WebSocketServer()
  server: Server;

  // 接続時にバッファサイズを初期化
  afterInit(server: Server) {
    console.log('WebSocket server initialized');
  }

  handleConnection(client: Socket) {
    console.log(`Client connected: ${client.id}`);
    // バッファ監視用のタイマー
    const interval = setInterval(() => {
      const buffered = client.conn.bufferedAmount;
      if (buffered > 1e6) { // 1MB 超えたら pause
        client.emit('pause');
      } else {
        client.emit('resume');
      }
    }, 500);
    client.data['bufferMonitor'] = interval;
  }

  handleDisconnect(client: Socket) {
    console.log(`Client disconnected: ${client.id}`);
    clearInterval(client.data['bufferMonitor']);
  }

  @SubscribeMessage('audio')
  async handleAudio(client: Socket, payload: any) {
    // payload は音声データのバイナリ
    client.emit('audio', payload);
  }
}
```

> **ポイント**  
> - `bufferedAmount` で送信バッファを監視し、必要に応じて `pause`/`resume` をクライアントへ送ります。  
> - `socket.io` を使うと自動で再接続が行われますが、失敗時に `reconnectionAttempts` を設定し

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
