---
title: "TypeScriptでDiscriminated Unionを使ったAPIエラー処理の型安全化"
emoji: "🛡️"
type: "tech"
topics: ["typescript", "cleanarchitecture", "frontend", "webdev", "types"]
published: true
---

## 背景と課題

Web アプリケーションでは、サーバーから取得したデータを UI に反映させる際に、**API エラー** が発生するケースが頻繁にあります。  
従来は `any` や `unknown` をそのまま扱い、`response.status` などを直接参照していましたが、型情報が不十分なために

* `undefined` 参照エラーが発生する  
* 新しいエラーコードが追加された際に **型安全性** が失われる  
* UI コンポーネント側で `if (response.error)` などの冗長なチェックが必要になる  

これらの問題を解決するために、**Discriminated Union** と **exhaustive never-check** を組み合わせた型安全なエラーハンドリングを実装する手法を紹介します。

## 解決アーキテクチャ

### 1. Discriminated Union でレスポンスを表現

`type` フィールドを使って、成功時と失敗時を区別します。  
`type` を共通の discriminant として持つことで、`switch` 文や `if` 文で型を絞り込むことができます。

```ts
type SuccessResponse<T> = {
  type: 'success';
  data: T;
};

type NotFoundError = {
  type: 'error';
  code: 404;
  message: string;
};

type UnauthorizedError = {
  type: 'error';
  code: 401;
  message: string;
};

type ApiError = NotFoundError | UnauthorizedError | { type: 'error'; code: number; message: string };

type ApiResponse<T> = SuccessResponse<T> | ApiError;
```

### 2. exhaustive never-check で漏れを検知

`switch` 文の `default` で `never` 型にキャストすることで、**新しいエラーコードが追加された際にコンパイルエラー** を発生させます。  
これにより、UI で未処理のエラーが発生するリスクを排除できます。

```ts
function handleResponse<T>(response: ApiResponse<T>) {
  switch (response.type) {
    case 'success':
      // 成功時の処理
      renderData(response.data);
      break;
    case 'error':
      // エラー時の処理
      showError(response.message);
      break;
    default:
      // ここに到達したら型安全性が失われている
      const _exhaustiveCheck: never = response;
      throw new Error(`Unhandled response type: ${_exhaustiveCheck}`);
  }
}
```

### 3. UI コンポーネントでの型安全な状態管理

React などの UI フレームワークでは、`useState` で状態を管理する際に同じ Discriminated Union を利用します。  
これにより、**状態遷移が型安全に保証**され、`undefined` 参照エラーを防げます。

```tsx
type UIState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; message: string };

function DataFetcher<T>() {
  const [state, setState] = useState<UIState<T>>({ status: 'idle' });

  const fetchData = async () => {
    setState({ status: 'loading' });
    const res = await fetch('/api/data');
    const json = await res.json() as ApiResponse<T>;
    handleResponse(json);
    if (json.type === 'success') {
      setState({ status: 'success', data: json.data });
    } else {
      setState({ status: 'error', message: json.message });
    }
  };

  // UI のレンダリングロジック
  // ...
}
```

## 実装コード

### TypeScript: API 呼び出しとレスポンス処理

```ts
// src/api.ts
export type SuccessResponse<T> = {
  type: 'success';
  data: T;
};

export type NotFoundError = {
  type: 'error';
  code: 404;
  message: string;
};

export type UnauthorizedError = {
  type: 'error';
  code: 401;
  message: string;
};

export type ApiError = NotFoundError | UnauthorizedError | { type: 'error'; code: number; message: string };

export type ApiResponse<T> = SuccessResponse<T> | ApiError;

//

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
