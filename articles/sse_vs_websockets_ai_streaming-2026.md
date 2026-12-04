---
title: "AIストリーミングUIでSSEとWebSocketを使い分ける方法と再接続戦略"
emoji: "🔌"
type: "tech"
topics: ["typescript", "websocket", "sse", "fastapi", "ai"]
published: true
---

## 背景と課題

近年、音声認識やテキスト生成といったAIサービスがブラウザ上でリアルタイムに結果を返すケースが増えてきました。  
その際に重要になるのは **低レイテンシ** と **安定した再接続** です。  
サーバー側は **Server‑Sent Events (SSE)** か **WebSocket** を選択することが多いですが、どちらを使うべきかはケースバイケースです。

| 特徴 | SSE | WebSocket |
|------|-----|-----------|
| 接続確立 | HTTP/1.1 で簡易 | TCP/TLS でフルダイレクト |
| データ形式 | 文字列 (EventSource) | バイナリ/文字列 |
| 双方向 | なし | あり |
| フロー制御 | なし (backpressure 低い) | あり (FlowControl) |
| 再接続 | 自動 (EventSource) | 手動 (クライアント実装) |

- **AI音声ストリーミング** では、サーバーは音声データを連続で送る必要があります。  
- **AIテキスト生成** では、文字列を1文字ずつ送ることが多く、**backpressure** を考慮した実装が求められます。  
- ネットワークが不安定な環境では **exponential backoff** を使った再接続戦略が不可欠です。

## 解決アーキテクチャ

### 1. 使い分けの原則

| シナリオ | 推奨プロトコル | 理由 |
|----------|----------------|------|
| 単方向のテキスト/音声ストリーム | SSE | 簡易実装、ブラウザ自動再接続 |
| 双方向の対話型AI | WebSocket | クライアントからの入力が必要 |
| 大容量バイナリデータ | WebSocket | バイナリフロー制御が可能 |
| ネットワークが不安定 | SSE + カスタム再接続 | EventSource の自動再接続が便利 |

### 2. 再接続戦略

- **SSE**  
  - `EventSource` は自動再接続をサポートしますが、再接続間隔はブラウザに依存します。  
  - `retry` イベントで再接続間隔を制御し、**exponential backoff** を実装します。  
- **WebSocket**  
  - `onclose` で再接続をトリガー。  
  - `setTimeout` を使い、指数関数的に増加する遅延を導入。  
  - 最大再接続回数を設定し、失敗時は UI に通知。

### 3. Backpressure の対策

- **SSE** はサーバー側で `flush` を頻繁に呼び出すことで、クライアント側のバッファを確実に空にします。  
- **WebSocket** では `socket.bufferedAmount` を監視し、一定サイズを超えたら送信を一時停止します。

## 実装コード

### 1. SSE で AI テキスト生成を受信（Python + FastAPI）

```python
# server.py
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
import asyncio

app = FastAPI()

async def event_generator():
    # 例: 1文字ずつ送信
    for ch in "こんにちは、AIです。":
        yield f"data: {ch}\n\n"
        await asyncio.sleep(0.1)  # backpressure をシミュレート

@app.get("/stream")
async def stream(request: Request):
    # SSE ヘッダーを設定
    return StreamingResponse(event_generator(), media_type="text/event-stream")
```

```html
<!-- client.html -->
<script>
  const es = new EventSource('/stream');
  es.addEventListener('message', e => {
    document.body.innerText += e.data; // 文字列をリアルタイムで表示
  });

  // 再接続間隔を制御
  es.addEventListener('retry', e => {
    const delay = Math.min(10000, 1000 * Math.pow(2, e.data)); // 2^n ms
    es.close();
    setTimeout(() => es = new EventSource('/stream'), delay);
  });
</script>
```

### 2. WebSocket で AI 音声ストリーミング（TypeScript + Node.js）

```ts
// server.ts
import { WebSocketServer } from 'ws';
import { Readable } from 'stream';

const wss = new WebSocketServer({ port: 8080 });

wss.on('connection', ws => {
  // 例: バイナリ音声データをストリームで送信
  const audioStream = Readable.from(Buffer.from([0x00, 0x01, 0x02, 0x03])); // 省略

  audioStream.on('data', chunk => {
    if (ws.readyState === ws.OPEN) {
      ws.send(chunk, { binary: true });
    }
  });

  // backpressure を監視
  ws.on('drain', () => {
    console.log('Client ready for more data');
  });

  ws.on('close', () => console.log('Connection closed'));
});
```

```ts
// client.ts
import WebSocket from 'ws';

let ws: WebSocket | null = null;
let reconnectAttempts = 0;

function connect() {
  ws = new WebSocket('ws://localhost:8080');

  ws.on('open', () => {
    console.log('Connected');
    reconnectAttempts = 0;
  });

  ws.on('message', (data: Buffer) => {
    // バイナリ音声データを再生
    // 例: AudioContext で再生
  });

  ws.on('close', () => {
    console.log('Connection closed, retrying...');
    const delay = Math.min(10000, 1000 * Math.pow(2, reconnectAttempts));
    reconnectAttempts++;
    setTimeout(connect, delay);
  });

  ws.on('error', err => console.error('WS error:', err));
}

connect();
```

## ハマりやすい注意点

| 項目 | 注意点 | 対策 |
|------|--------|------|
| **ブラウザ互換性** | SSE は IE でサポートされていない | ポリフィルを導入、または WebSocket を併用 |
| **再接続の無限ループ** | `retry` イベントで無限に再接続すると UI がフリーズ | 最大再接続回数を設定し、失敗時はユーザーに通知 |
| **Backpressure の見落とし** | SSE

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
