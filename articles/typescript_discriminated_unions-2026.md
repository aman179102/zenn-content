---
title: "Discriminated Unionで型安全にAPIエラー処理を実装する方法"
emoji: "🛡️"
type: "tech"
topics: ["typescript", "cleanarchitecture", "frontend", "webdev", "types"]
published: true
---

## 背景と課題

Webアプリケーションでは、APIから取得したデータを UI に反映する際に、成功レスポンスとエラーレスポンスを同じ型で扱うケースが多くあります。  
JavaScript では `any` や `unknown` を使って一時的に型を回避することができますが、実際には **型安全性が失われ、実行時に `undefined` などの予期せぬエラーが発生** しやすくなります。  

特に複雑な UI 状態（例：検索結果一覧、詳細表示、エラーメッセージの表示）を管理する際に、  
- 成功時のデータ構造  
- エラー時のメッセージやコード  
- ローディング状態  

を一つのオブジェクトにまとめると、型定義が煩雑になり、**switch 文や if 文での判定ミス** が起きやすくなります。  

## 解決アーキテクチャ

### 1. Discriminated Union を使う

`Discriminated Union`（区別付きユニオン）は、共通のプロパティ（ディスクリミネータ）を持つ複数の型をまとめる手法です。  
```ts
type ApiResponse<T> =
  | { status: 'success'; data: T }
  | { status: 'error'; error: ApiError };
```
`status` がディスクリミネータで、`success` と `error` の 2 つのケースを明示的に区別します。  
これにより、TypeScript は `status` の値に応じて `data` と `error` の型を自動で絞り込みます。

### 2. exhaustive never-check で漏れを防止

`switch` 文や `if` 文でディスクリミネータを判定した後、`never` 型を使って **すべてのケースが網羅されているか** をコンパイル時に検証します。  
```ts
function handleResponse<T>(res: ApiResponse<T>) {
  switch (res.status) {
    case 'success':
      // res.data は T 型
      break;
    case 'error':
      // res.error は ApiError 型
      break;
    default:
      // ここに来ることはないはず
      const _exhaustiveCheck: never = res;
      throw new Error(`Unhandled status: ${_exhaustiveCheck}`);
  }
}
```
`default` ブロックで `never` 型に代入することで、将来的に `status` に新しい値を追加した際にコンパイルエラーが発生し、**未処理のケースを見逃さない** 仕組みになります。

### 3. UI State への組み込み

UI の状態は「ローディング」「成功」「エラー」の 3 つの状態を持つことが多いです。  
```ts
type UiState<T> =
  | { phase: 'loading' }
  | { phase: 'ready'; response: ApiResponse<T> };
```
`phase` をディスクリミネータにし、`ready` のときだけ `response` を持つようにします。  
これにより、`phase` が `loading` の時に `response` を参照しようとするとコンパイルエラーになります。

## 実装コード

### 1. TypeScript での API レスポンス定義とハンドリング

```ts
// api.ts
export interface ApiError {
  code: number;
  message: string;
}

export type ApiResponse<T> =
  | { status: 'success'; data: T }
  | { status: 'error'; error: ApiError };

export async function fetchUser(id: number): Promise<ApiResponse<User>> {
  try {
    const res = await fetch(`/api/users/${id}`);
    const json = await res.json();
    if (res.ok) {
      return { status: 'success', data: json as User };
    } else {
      return { status: 'error', error: { code: res.status, message: json.message } };
    }
  } catch (e) {
    return { status: 'error', error: { code: 500, message: 'Network error' } };
  }
}
```

```ts
// uiState.ts
import { ApiResponse, ApiError } from './api';

export type UiState<T> =
  | { phase: 'loading' }
  | { phase: 'ready'; response: ApiResponse<T> };

export function handleUiState<T>(state: UiState<T>) {
  switch (state.phase) {
    case 'loading':
      console.log('Loading...');
      break;
    case 'ready':
      // response は ApiResponse<T> 型
      switch (state.response.status) {
        case 'success':
          console.log('User data:', state.response.data);
          break;
        case 'error':
          console.error('API error:', state.response.error);
          break;
        default:
          // exhaustive check
          const _exhaustive: never = state.response;
          throw new Error(`Unhandled response status: ${_exhaustive}`);
      }
      break;
    default:
      const _exhaustive: never = state;
      throw new Error(`Unhandled UI phase: ${_exhaustive}`);
  }
}
```

### 2. Python で API エラーを模擬し、TypeScript へ渡すサンプル

```python
# mock_api.py
import json
import random
from http.server import BaseHTTPRequestHandler, HTTPServer

class MockHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path.startswith("/api/users/"):
            user_id = int(self.path.split("/")[-1])
            if random.random() < 0.7:
                # 成功レスポンス
                self.send_response(200)
                self.send_header("Content-Type", "application/json")
                self.end_headers()
                self.wfile.write(json.dumps({"id": user_id, "name": "Alice"}).encode())
            else:
                #

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
