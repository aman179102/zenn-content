---
title: "TypeScriptでAPIエラー処理をDiscriminated Unionで型安全に実装"
emoji: "🛡️"
type: "tech"
topics: ["typescript", "cleanarchitecture", "frontend", "webdev", "types"]
published: true
---

## 背景と課題
Web アプリケーションでは、API から取得したデータを UI に反映する際に、成功・失敗の状態を正確に扱うことが不可欠です。  
従来は `any` や `unknown` を使ってエラーを捕捉し、`if (error)` で分岐させるケースが多く、  
型安全性が低く、実行時に `undefined` へのアクセスでクラッシュするリスクが残ります。

TypeScript の **Discriminated Union** と **exhaustive never-check** を組み合わせることで、  
「すべてのケースを網羅しているか」をコンパイル時に検証し、  
ランタイムエラーを未然に防ぐ手法を紹介します。

## 解決アーキテクチャ
1. **API レスポンスの型を Discriminated Union で定義**  
   ```ts
   type ApiResponse =
     | { type: 'success'; data: UserData }
     | { type: 'clientError'; status: 400 | 404; message: string }
     | { type: 'serverError'; status: 500; message: string }
     | { type: 'networkError'; message: string };
   ```
2. **UI ステートを Discriminated Union で表現**  
   ```ts
   type UiState =
     | { status: 'idle' }
     | { status: 'loading' }
     | { status: 'loaded'; data: UserData }
     | { status: 'error'; error: ApiError };
   ```
3. **`assertNever` ユーティリティで exhaustive check を実装**  
   ```ts
   function assertNever(x: never): never {
     throw new Error(`Unhandled case: ${JSON.stringify(x)}`);
   }
   ```
4. **API 呼び出し結果を UI ステートへ変換**  
   `switch` 文で `type` を判定し、`assertNever` で未処理ケースを検知。

## 実装コード
### 1. API レスポンスと UI ステートの型定義
```ts
// user.ts
export interface UserData {
  id: number;
  name: string;
  email: string;
}

// apiResponse.ts
import { UserData } from './user';

export type ApiResponse =
  | { type: 'success'; data: UserData }
  | { type: 'clientError'; status: 400 | 404; message: string }
  | { type: 'serverError'; status: 500; message: string }
  | { type: 'networkError'; message: string };

// uiState.ts
import { UserData } from './user';

export type UiState =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'loaded'; data: UserData }
  | { status: 'error'; error: ApiError };

export type ApiError =
  | { type: 'clientError'; status: 400 | 404; message: string }
  | { type: 'serverError'; status: 500; message: string }
  | { type: 'networkError'; message: string };
```

### 2. API 呼び出しと UI ステート変換
```ts
// apiService.ts
import { ApiResponse } from './apiResponse';
import { fetchUser } from './fetcher'; // 実際の fetch 実装

export async function getUser(id: number): Promise<ApiResponse> {
  try {
    const res = await fetchUser(id);
    if (!res.ok) {
      if (res.status === 400 || res.status === 404) {
        return { type: 'clientError', status: res.status, message: res.statusText };
      }
      if (res.status === 500) {
        return { type: 'serverError', status: 500, message: 'Internal Server Error' };
      }
    }
    const data = await res.json();
    return { type: 'success', data };
  } catch (e) {
    return { type: 'networkError', message: (e as

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
