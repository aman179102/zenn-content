---
title: "AIストリーミングUIでSSEとWebSocketを使い分ける方法と再接続戦略"
emoji: "🔌"
type: "tech"
topics: ["typescript", "websocket", "sse", "fastapi", "ai"]
published: true
---

## 背景と課題

AI音声合成やチャットボットのようなリアルタイム音声／テキストストリーミングサービスでは、サーバーからクライアントへ継続的にデータを送る必要があります。  
代表的な実装手段としては **Server‑Sent Events (SSE)** と **WebSocket** が挙げられますが、どちらを選択すべきかはケースバイケースです。  
また、ネットワーク障害時の再接続戦略も重要で、単純に再接続だけではなく **backpressure**（送信側が受信側の処理速度に合わせてデータ量を調整する仕組み）や **exponential backoff**（再接続間隔を指数関数的に伸ばす）を組み合わせることで、ユーザー体験を大幅に向上させることができます。

### 主な課題
1. **データ量と帯域幅**：音声データはバイナリストリームで、テキストは頻繁に更新される。  
2. **再接続の安定性**：頻繁に切断される環境でもスムーズに再接続できるか。  
3. **バックプレッシャー**：クライアントが処理できる速度に合わせてサーバー側がデータ送信を制御できるか。  
4. **実装の複雑さ**：SSEは単純なHTTP/1.1で実装できるが、WebSocketはフルデュプレックス通信を扱うため、実装がやや複雑になる。

## 解決アーキテクチャ

| 項目 | SSE | WebSocket |
|------|-----|-----------|
| **プロトコル** | HTTP/1.1 | HTTP/1.1 → WebSocket (RFC 6455) |
| **データ形式** | テキスト（JSON, plain text） | バイナリ／テキスト |
| **フルデュプレックス** | なし | あり |
| **バックプレッシャー** | 送信側は `EventSource` の `onerror` で再接続を試みるだけ | `WebSocket` の `send` がブロックされることはないが、`queue` を管理して制御可能 |
| **再接続** | 自動で `EventSource` が再接続（リトライ間隔はブラウザ依存） | アプリ側で `setTimeout` で再接続、exponential backoff を実装 |
| **実装の容易さ** | 低 | 高 |
| **ブラウザ互換性** | ほぼ全て | ほぼ全て（古いIEは非対応） |

### 推奨シナリオ
- **音声ストリーミング**：WebSocket がバイナリストリームを扱えるため、音声データの送受信に最適。  
- **テキストチャット**：SSE で簡潔に実装でき、クライアント側で `EventSource` を利用するだけで済む。  
- **バックプレッシャーが必要**：WebSocket で `queue` を管理し、クライアントが処理できる速度に合わせて送信を制御。  

## 実装コード

### 1. SSE を使ったテキストストリーミング（Python + FastAPI）

```python
# server.py
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
import asyncio
import json

app = FastAPI()

async def event_generator():
    """サーバーからクライアントへテキストイベントを送るジェネレータ"""
    for i in range(10):
        data = {"message": f"イベント {i}"}
        # SSE フォーマット: data: <JSON>\n\n
        yield f"data: {json.dumps(data)}\n\n"
        await asyncio.sleep(1)  # 1秒ごとに送信

@app.get("/stream")
async def stream(request: Request):
    """
    SSE エンドポイント
    クライアントが切断したらジェネレータを停止
    """
    async def generator():
        async for chunk in event_generator():
            # クライアントが切断したら停止
            if await request.is_disconnected():
                break
            yield chunk.encode("utf-8")

    return StreamingResponse(generator(), media_type="text/event-stream")
```

**ポイント**  
- `StreamingResponse` に `media_type="text/event-stream"` を指定することで、FastAPI が自動的に SSE ヘッダーを設定します。  
- `request.is_disconnected()` でクライアントの切断を検知し、リソースを解放します。  

### 2. WebSocket を使った音声ストリーミング（TypeScript + Node.js）

```ts
// server.ts
import { createServer } from "http";
import { WebSocketServer } from "ws";
import { Readable } from "stream";

const server = createServer();
const wss = new WebSocketServer({ server });

wss.on("connection", (ws) => {
  console.log("WebSocket connected");

  // バイナリストリームを作成（例: 1秒ごとにサンプルデータを送信）
  const audioStream = new Readable({
    read() {
      // ここではランダムなバイナリデータを生成
      const buffer = Buffer.alloc(16000); // 16KB
      this.push(buffer);
      setTimeout(() => this.read(0), 1000); // 1秒ごとに送信
    },
  });

  audioStream.on("data", (chunk) => {
    if (ws.readyState === ws.OPEN) {
      ws.send(chunk); // バイナリデータを送信
    }
  });

  ws.on("close", () => {
    console.log("WebSocket closed");
    audioStream.destroy(); // ストリームを終了
  });
});

server.listen(8080, () => console.log("Server listening on 8080"));
```

**ポイント**  
- `Readable` ストリームを利用して、サーバー側で音声データを継続的に生成します。  
- `ws.send` は非同期でバイナリデータを送信でき、クライアント側は `binaryType = "arraybuffer"` で受信します。  

### 3. クライアント側の再接続戦略（TypeScript）

```ts
// client.ts
const url = "ws://localhost:8080";
let ws: WebSocket | null = null;
let reconnectAttempts = 0;

function connect() {
  ws = new WebSocket(url);
  ws.binaryType = "arraybuffer";

  ws.onopen = () => {
    console.log("Connected");
    reconnectAttempts = 0; // 成功したらリトライカウンタリ

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
