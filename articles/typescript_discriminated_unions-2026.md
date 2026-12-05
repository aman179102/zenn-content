---
title: "TypeScriptのDiscriminated UnionでAPIエラー処理を型安全に"
emoji: "🛡️"
type: "tech"
topics: ["typescript", "cleanarchitecture", "frontend", "webdev", "types"]
published: true
---

## 背景と課題

Webアプリケーションでは、サーバーから取得したデータを UI に反映する際に、**API エラー**をどう扱うかが重要です。  
従来は `try/catch` で例外を捕捉し、`error` オブジェクトをそのまま UI に渡すケースが多く、型安全性が低く、実行時に `undefined` 参照が発生するリスクがあります。

- **例**  
  ```ts
  try {
    const data = await fetchUser(id);
    setUser(data);
  } catch (e) {
    setError(e); // e は any になる
  }
  ```

`e` が `any` になると、UI で `e.message` を参照した際に `undefined` になる可能性があるため、ユーザーに不具合を見せてしまいます。  
また、複数の API エラー型が存在する場合、型ごとの処理を忘れやすく、保守性が低下します。

## 解決アーキテクチャ

### 1. Discriminated Union でエラーを表現

`type` フィールドを持つ **Discriminated Union** を定義し、API から返ってくるエラーを型安全に表現します。  
これにより、`switch` 文で `type` を判定した際に TypeScript が残りのケースを検知し、**exhaustive never-check** が可能になります。

```ts
type ApiError =
  | { type: 'NETWORK'; message: string }
  | { type: 'VALIDATION'; errors: Record<string, string> }
  | { type: 'SERVER'; code: number; message: string };
```

### 2. エラーハンドラの抽象化

`handleApiError` 関数で `ApiError` を受け取り、UI で表示するメッセージを生成します。  
`never` 型を使った exhaustive check により、将来的に新しいエラー型を追加した際にコンパイルエラーで忘れを防げます。

```ts
function handleApiError(error: ApiError): string {
  switch (error.type) {
    case 'NETWORK':
      return '通信に失敗しました。再度お試しください。';
    case 'VALIDATION':
      return Object.values(error.errors).join(' ');
    case 'SERVER':
      return `サーバーエラー（${error.code}）: ${error.message}`;
    default:
      // never 型で未処理ケースを検知
      const _exhaustiveCheck: never = error;
      return _exhaustiveCheck;
  }
}
```

### 3. API 呼び出し側で型を保証

`axios` などで取得したレスポンスを `ApiError` に変換し、型安全に渡します。  
`axios` の `response` は `any` になるため、レスポンスを検証するユーティリティを作成します。

```ts
import axios, { AxiosError } from 'axios';

async function fetchUser(id: string): Promise<User> {
  try {
    const res = await axios.get(`/api/users/${id}`);
    return res.data as User; // 成功時は User 型
  } catch (err) {
    const apiError = parseAxiosError(err as AxiosError);
    throw apiError; // ApiError 型で再スロー
  }
}
```

```ts
function parseAxiosError(err: AxiosError): ApiError {
  if (!err.response) {
    return { type: 'NETWORK', message: err.message };
  }
  const { status, data } = err.response;
  if (status === 400 && data.errors) {
    return { type: 'VALIDATION', errors: data.errors };
  }
  return { type: 'SERVER', code: status, message: data.message ?? '不明なエラー' };
}
```

## 実装コード

### TypeScript: API 呼び出しとエラー処理

```ts
// src/api/user.ts
import axios, { AxiosError } from 'axios';

export interface User {
  id: string;
  name: string;
  email: string;
}

export type ApiError =
  | { type: 'NETWORK'; message: string }
  | { type: 'VALIDATION'; errors: Record<string, string> }
  | { type: 'SERVER'; code: number; message: string };

export async function fetchUser(id: string): Promise<User> {
  try {
    const res = await axios.get(`/api/users/${id}`);
    return res.data as User;
  } catch (err) {
    throw parseAxiosError(err as AxiosError);
  }
}

function parseAxiosError(err: AxiosError): ApiError {
  if (!err.response) {
    return { type: 'NETWORK', message: err.message };
  }
  const { status, data } = err.response;
  if (status === 400 && data.errors) {
    return { type: 'VALIDATION', errors: data.errors };
  }
  return { type: 'SERVER', code: status, message: data.message ?? '不明なエラー' };
}
```

### React コンポーネントでの使用例

```tsx
// src/components/UserProfile.tsx
import React, { useEffect, useState } from 'react';
import { fetchUser, User, ApiError } from '../api/user';

export const UserProfile: React.FC<{ userId: string }> = ({ userId }) => {
  const [user, setUser] = useState<User | null>(null);
  const [errorMsg, setErrorMsg] = useState<string | null>(null);

  useEffect(() => {
    fetchUser(userId)
      .then(setUser)
      .catch((err: ApiError) => setErrorMsg(handleApiError(err)));
  }, [userId]);

  if (errorMsg) return <div className="error">{errorMsg}</div>;
  if (!user) return <div>Loading...</div>;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
};

function handleApiError(error: ApiError): string {
  switch (error.type) {
    case 'NETWORK':
      return '通信に失敗しました。再度お試しください。';
    case 'VALIDATION':
      return Object.values(error.errors).join(' ');
    case 'SERVER':
      return `サーバーエラー（${error.code}）: ${error.message}`;
    default:
      const _exhaustiveCheck: never = error;
      return _exhaustiveCheck;
  }
}
```

### Python: API スキーマから TypeScript 型を自動生成

実際のプロジェクトでは、OpenAPI などで定義されたスキーマから TypeScript の型を生成することが多いです。  
以下は簡易的なスクリプト例です。

```python
# scripts/generate_ts_types.py
import json
import sys

SCHEMA_FILE = sys.argv[1]
OUTPUT_FILE = sys.argv[2]

with open(SCHEMA_FILE) as f:

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
