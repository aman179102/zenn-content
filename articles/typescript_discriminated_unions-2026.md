---
title: "Discriminated UnionでAPIエラーを型安全に処理する方法"
emoji: "🛡️"
type: "tech"
topics: ["typescript", "cleanarchitecture", "frontend", "webdev", "types"]
published: true
---

## 背景と課題
Web アプリケーションでは、バックエンドから返ってくるレスポンスをそのまま UI に渡すと、  
`undefined` などの予期せぬ値が発生し、実行時にクラッシュしてしまうケースが多くあります。  
特に **API エラー** は HTTP ステータスコードだけでなく、エラーメッセージや詳細情報を持つことが多く、  
型安全に扱うのが難しい点が課題です。

- **動的なエラー構造**：同じ API でもエラー種別が複数存在し、型定義が煩雑になる  
- **ランタイムエラー**：`response.data` が `undefined` になると `response.data.message` で例外が発生  
- **保守性の低下**：エラー種別が増えるたびに `if` 文を書き直す必要がある  

そこで、TypeScript の **Discriminated Union** と **exhaustive never-check** を組み合わせることで、  
「エラー種別を漏れなく処理できる」型安全なコードを実現します。

## 解決アーキテクチャ
1. **共通の discriminant プロパティ**（例：`type`）を持つエラー型を定義  
2. 各エラー種別をユニオン型にまとめ、`type` で区別  
3. `switch` 文で `type` を分岐し、**never** 型を使って未処理ケースを検知  
4. UI では `useState` で `ApiResponse<T>` を管理し、`isLoading`・`error`・`data` を分離  

この設計により、  
- コンパイル時に「未処理のエラー種別があるか」を検出  
- `undefined` へのアクセスを防止  
- 新しいエラー種別を追加する際は、型定義と `switch` の両方を更新するだけ  

## 実装コード

### 1. API レスポンスとエラー型の定義

```ts
// src/types/api.ts
export type SuccessResponse<T> = {
  type: 'success';
  data: T;
};

export type NotFoundError = {
  type: 'not_found';
  message: string;
};

export type ValidationError = {
  type: 'validation';
  errors: Record<string, string>;
};

export type ServerError = {
  type: 'server';
  code: number;
  message: string;
};

export type ApiError =
  | NotFoundError
  | ValidationError
  | ServerError;

export type ApiResponse<T> = SuccessResponse<T> | ApiError;
```

- `type` プロパティを discriminant として使用  
- `ApiError` は複数のエラー種別をユニオン化  
- `ApiResponse<T>` は成功時とエラー時を統一的に扱える  

### 2. API 呼び出しと型安全なハンドリング

```ts
// src/api/user.ts
import { ApiResponse, SuccessResponse, ApiError } from '../types/api';

export async function fetchUser(id: string): Promise<ApiResponse<User>> {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) {
      // エラー種別を判定して返却
      const errorBody = await res.json();
      switch (res.status) {
        case 404:
          return { type: 'not_found', message: errorBody.message };
        case 422:
          return { type: 'validation', errors: errorBody.errors };
        default:
          return { type: 'server', code: res.status, message: errorBody.message };
      }
    }
    const data = await res.json();
    return { type: 'success', data } as SuccessResponse<User>;
  } catch (e) {
    // ネットワークエラー等は server エラーとして扱う
    return { type: 'server', code: 0, message: (e as Error).message };
  }
}
```

- `switch` で `res.status` を分岐し、`type` を明示的に返却  
- `as SuccessResponse<User>` で型アサーションを行い、`type` を揃える  

### 3. React コンポーネントでの利用例

```tsx
// src/components/UserProfile.tsx
import { useEffect, useState } from 'react';
import { fetchUser, ApiResponse } from '../api/user';

type User = { id: string; name: string; email: string };

export default function UserProfile({ userId }: { userId: string }) {
  const [state, setState] = useState<ApiResponse<User> | null>(null);

  useEffect(() => {
    fetchUser(userId).then(setState);
  }, [userId]);

  if (!state) return <div>Loading...</div>;

  // exhaustive check with never
  switch (state.type) {
    case 'success':
      return (
        <div>
          <h2>{state.data.name}</h2>
          <p>{state.data.email}</p>
        </div>
      );
    case 'not_found':
      return <div>User not found: {state.message}</div>;
    case 'validation':
      return (
        <div>
          <h3>Validation Errors</h3>
          <ul>
            {Object.entries(state.errors).map(([field, msg]) => (
              <li key={field}>
                {field}: {msg}
              </li>
            ))}
          </ul>
        </div>
      );
    case 'server':
      return <div>Server error ({state.code}): {state.message}</div>;
    default:
      // never 型で未処理ケースを検知
      const _exhaustiveCheck: never = state;
      return null;
  }
}
``

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
