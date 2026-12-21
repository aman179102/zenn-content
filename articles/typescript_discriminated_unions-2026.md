---
title: "TypeScriptのDiscriminated UnionでAPIエラー処理を型安全に"
emoji: "🛡️"
type: "tech"
topics: ["typescript", "cleanarchitecture", "frontend", "webdev", "types"]
published: true
---

## 背景と課題

Webアプリケーションでは、バックエンドから取得したデータを UI に反映させる際に、**API エラー**を安全に扱うことが重要です。  
従来は、`any` や `unknown` をそのまま扱い、`response.error` などを直接参照するケースが多く、型安全性が低下します。  
その結果、実行時に `undefined` 参照エラーが発生し、ユーザー体験を損ねるケースが頻発します。

特に **複雑な UI 状態**（例えば、複数のタブやモーダルを同時に扱う場合）では、状態遷移が増える分、型安全性を保つことが難しくなります。  
そこで、TypeScript の **Discriminated Union** と **exhaustive never-check** を組み合わせて、API エラー処理を型安全に実装する方法を紹介します。

## 解決アーキテクチャ

1. **API レスポンスを Discriminated Union で定義**  
   - 成功時 (`SuccessResponse`) と失敗時 (`ErrorResponse`) を明示的に区別。  
   - `type` フィールドをディスクリミネータに設定。

2. **型ガード関数**  
   - `isSuccessResponse` / `isErrorResponse` を実装し、実行時に型を絞り込む。

3. **exhaustive never-check**  
   - `switch` 文で `type` を分岐し、`default` で `never` を返すことで、将来の変更を検知。

4. **UI コンポーネントでの状態管理**  
   - `useState` で `ApiState` を保持し、`loading`・`data`・`error` を分離。  
   - `error` は `ErrorResponse` 型で安全に扱える。

5. **Python での API エラー例**  
   - バックエンド側で同様の構造を返す例を示し、フロントエンドとの整合性を確認。

## 実装コード

### 1. TypeScript での API レスポンス型定義

```ts
// apiTypes.ts
export type SuccessResponse<T> = {
  type: 'success';
  data: T;
};

export type ErrorResponse = {
  type: 'error';
  status: number;
  message: string;
};

export type ApiResponse<T> = SuccessResponse<T> | ErrorResponse;

// 型ガード
export function isSuccessResponse<T>(res: ApiResponse<T>): res is SuccessResponse<T> {
  return res.type === 'success';
}

export function isErrorResponse(res: ApiResponse<any>): res is ErrorResponse {
  return res.type === 'error';
}
```

### 2. React コンポーネントでの状態管理

```tsx
// UserList.tsx
import React, { useEffect, useState } from 'react';
import { ApiResponse, isSuccessResponse, isErrorResponse } from './apiTypes';

type User = { id: number; name: string };

const fetchUsers = async (): Promise<ApiResponse<User[]>> => {
  try {
    const res = await fetch('/api/users');
    const json = await res.json();
    if (res.ok) {
      return { type: 'success', data: json };
    } else {
      return { type: 'error', status: res.status, message: json.message };
    }
  } catch (e) {
    return { type: 'error', status: 500, message: 'Network error' };
  }
};

const UserList: React.FC = () => {
  const [state, setState] = useState<ApiResponse<User[]> | null>(null);

  useEffect(() => {
    fetchUsers().then(setState);
  }, []);

  if (!state) return <div>Loading...</div>;

  // exhaustive never-check
  switch (state.type) {
    case 'success':
      return (
        <ul>
          {state.data.map(u => (
            <li key={u.id}>{u.name}</li>
          ))}
        </ul>
      );
    case 'error':
      return <div>Error {state.status}: {state.message}</div>;
    default:
      // ここで never 型になるため、型安全性が保証される
      const _exhaustiveCheck: never = state;
      return null;
  }
};

export default UserList;
```

### 3. Python バックエンドでの同構造レスポンス

```python
# views.py (Django Rest Framework の例)
from rest_framework.response import Response
from rest_framework import status

def get_users(request):
    try:
        users = User.objects.all()
        data = [{'id': u.id, 'name': u.name} for u in users]
        return Response({'type': 'success', 'data': data}, status=status.HTTP_200_OK)
    except Exception as e:
        return Response(
            {'type': 'error', 'status': 500, 'message': str(e)},
            status=status.HTTP_500_INTERNAL_SERVER_ERROR
        )
```

> **ポイント**  
> - フロントエンドとバックエンドで同じ `type` フィールドを使うことで、型安全性を確保。  
> - Python では `Response` に `type` を付与し、TypeScript で `isSuccessResponse` / `isErrorResponse` が正しく判定できるようにする。

## ハマりやすい注意点

| 項目 | 具体例 | 回避策 |
|------|--------|--------|
| **ディスクリミネータの名前が重複** | `type` 以外に `status` などを使うと衝突 | `kind` や `result` など一意の名前を採用 |
| **型ガードの実装忘れ** | `isSuccessResponse` を呼ばずに直接 `state.data` を参照 | 型ガードを必ず呼び出し、`never` チェックを入れる |
| **API 変更時の型不一致** | バックエンドで `error` フィールド名を変える | API ドキュメントを更新し、型定義を同期 |
| **React の `useState` の初期値** | `null` ではなく `undefined` を使うと型推論が曖昧 | `useState<ApiResponse<T> | null>(null)` と明示 |
| **exhaustive never-check の忘れ** | `switch` の `default` を省略 | `default: const _exhaustive: never = state;` を必ず書く |

---

TypeScript の Discriminated Union と exhaustive never-check を活用することで、**API エラー処理の型安全性**を高め、実行時の `undefined` 参照エラーを未然に防ぐことができます。  
特に UI が

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
