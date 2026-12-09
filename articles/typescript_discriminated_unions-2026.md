---
title: "TypeScriptのDiscriminated UnionでAPIエラー処理を型安全に"
emoji: "🛡️"
type: "tech"
topics: ["typescript", "cleanarchitecture", "frontend", "webdev", "types"]
published: true
---

## 背景と課題

Web アプリケーションでは、サーバーから取得したデータを UI に反映する際に、**API エラー**をどう扱うかが大きな課題です。  
典型的な実装は次のようになります。

```ts
// 例: API 呼び出しのレスポンス型
type ApiResponse = { success: true; data: any } | { success: false; error: string };

async function fetchData(): Promise<ApiResponse> {
  try {
    const res = await fetch('/api/data');
    if (!res.ok) throw new Error(res.statusText);
    const data = await res.json();
    return { success: true, data };
  } catch (e) {
    return { success: false, error: e.message };
  }
}
```

UI 側では `success` フラグをチェックして分岐しますが、**型安全性が低い**ため、`data` が `undefined` のまま使われてしまうケースがあります。  
さらに、複数の API を組み合わせると、エラー種別が増え、`if (response.success)` だけでは十分に判別できません。  

## 解決アーキテクチャ

TypeScript の **Discriminated Union** と **exhaustive `never` チェック** を組み合わせることで、  
1. エラー種別を明確に定義  
2. UI での分岐を型安全に  
3. 変更時にコンパイルエラーで検出  

という三つのメリットを実現します。  

### 1. エラー種別を列挙型で定義

```ts
// 例: API エラーの種類
enum ApiErrorType {
  Network = 'NETWORK',
  Validation = 'VALIDATION',
  Server = 'SERVER',
}
```

### 2. Discriminated Union でレスポンスを表現

```ts
type SuccessResponse<T> = { type: 'success'; data: T };
type ErrorResponse = {
  type: 'error';
  error: { type: ApiErrorType; message: string };
};

type ApiResult<T> = SuccessResponse<T> | ErrorResponse;
```

### 3. `never` で exhaustive チェック

```ts
function handleResponse<T>(res: ApiResult<T>) {
  switch (res.type) {
    case 'success':
      // ここで `res.data` は必ず存在
      return res.data;
    case 'error':
      // エラー種別に応じて処理
      if (res.error.type === ApiErrorType.Network) {
        console.warn('ネットワークエラー', res.error.message);
      } else {
        console.error('その他のエラー', res.error.message);
      }
      return null;
    default:
      // `never` により、追加されたケースをコンパイル時に検出
      const _exhaustiveCheck: never = res;
      return _exhaustiveCheck;
  }
}
```

## 実装コード

以下に、実際に API 呼び出しから UI への流れを示すサンプルコードを掲載します。  
コメントは日本語で書き、必要に応じて英語の技術用語を挿入しています。

```ts
// ====================
// 1. 型定義
// ====================

enum ApiErrorType {
  Network = 'NETWORK',
  Validation = 'VALIDATION',
  Server = 'SERVER',
}

type SuccessResponse<T> = { type: 'success'; data: T };
type ErrorResponse = {
  type: 'error';
  error: { type: ApiErrorType; message: string };
};

type ApiResult<T> = SuccessResponse<T> | ErrorResponse;

// ====================
// 2. API 呼び出し
// ====================

async function fetchUser(id: number): Promise<ApiResult<{ id: number; name: string }>> {
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) {
      // HTTP ステータスが 200 系外
      return {
        type: 'error',
        error: { type: ApiErrorType.Server, message: res.statusText },
      };
    }
    const data = await res.json();
    return { type: 'success', data };
  } catch (e) {
    // ネットワークエラーなど
    return {
      type: 'error',
      error: { type: ApiErrorType.Network, message: e.message },
    };
  }
}

// ====================
// 3. UI での処理
// ====================

async function renderUser(id: number) {
  const result = await fetchUser(id);

  switch (result.type) {
    case 'success':
      // ここで `result.data` は必ず存在する
      console.log(`ユーザー名: ${result.data.name}`);
      break;
    case 'error':
      // エラー種別に応じて UI を分岐
      if (result.error.type === ApiErrorType.Network) {
        alert('ネットワークエラーが発生しました。再試行してください。');
      } else if (result.error.type === ApiErrorType.Validation) {
        alert('入力が不正です。');
      } else {
        alert('サーバー側でエラーが発生しました。');
      }
      break;
    default:
      // `never` で exhaustive チェック
      const _exhaustive: never = result;
      console.error('未処理のケース', _exhaustive);
  }
}
```

### Python での類似パターン

TypeScript 以外でも同様の型安全性を実現したい場合、Python では `typing` モジュールの `TypedDict` と `Union` を組み合わせます。

```python
# ====================
# 1. 型定義 (Python)
# ====================
from typing import TypedDict, Union, Literal

class SuccessResponse(TypedDict):
    type: Literal['success']
    data: dict

class ErrorResponse(TypedDict):
    type: Literal['error']
    error: dict

ApiResult = Union[SuccessResponse, ErrorResponse]

# ====================
# 2. API 呼び出し (Python)
# ====================
import requests

def fetch_user(id: int) -> ApiResult:
    try:
        resp = requests.get(f'https://api.example.com/users/{id}')
        resp.raise_for_status()
        return {'type': 'success', 'data': resp.json()}
    except requests.RequestException as e:
        return {'type': 'error', 'error': {'type': 'NETWORK', 'message': str(e)}}
```

## ハマりやすい注意点

| 項目 | ポイント | 具体例 |
|------|-----------|--------|
| **型の更新** | `enum` に新しいエラー種別を追加したら、必ず `switch` の `default` を確認 | `case 'error':` の中で `if (res.error.type === ApiErrorType.NewError)` を忘れない |
| **`never` チェック** | `default` で `never` を使わないと、型安全が失われる | `const _exhaustive: never = res;` を必ず書く |
| **非同期処理の型** | `Promise<ApiResult<T>>` を返す関数は、呼び出し側で `await` を忘れない | `const result = await fetchUser(id);` |
| **UI の再レンダリング** | エラー時に `null` を返すと、React などで `undefined` 参照が起きる | `return null;` ではなく、UI コンポーネントを分岐させる |
| **型エイリアスの再利用** |

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
