---
title: "React useEffect の非同期ハイドレーション競合を防ぐ設計パターン"
emoji: "⚛️"
type: "tech"
topics: ["react", "typescript", "nextjs", "frontend", "debugging"]
published: true
---

## 背景と課題

React でサーバーサイドレンダリング（SSR）を行う際、**hydration**（クライアント側でサーバーが生成した HTML を React の仮想 DOM と同期させる処理）が重要です。  
しかし、`useEffect` 内で非同期処理を行い、子コンポーネントをマウントした直後に状態を更新すると、**parent → child → hydration** の順序で実行されると、子コンポーネントの初期状態が遅延した親側のストレージ復元（localStorage など）に上書きされることがあります。  

この競合は以下のようなケースで顕著です。

1. **親コンポーネント** が `useEffect` で `localStorage` から設定を取得し、`setState` で更新する。  
2. **子コンポーネント** が `useEffect` 内で API を呼び出し、取得したデータで状態を更新する。  
3. SSR で生成された HTML がクライアントに渡され、React が **hydrate** するタイミングで子コンポーネントの状態が親の更新より遅れている場合、子の状態が親の設定を上書きしてしまう。  

結果として、ユーザーが期待する設定（テーマ、言語設定など）が失われ、UI が不安定になるケースが発生します。

## 解決アーキテクチャ

以下の設計パターンを採用することで、競合を防止できます。

| 目的 | 実装手段 | 具体例 |
|------|----------|--------|
| **親の初期値を確実に保持** | `useRef` で初期値を保持 | `const initTheme = useRef<string | null>(null);` |
| **子の非同期更新を親の状態に合わせて調整** | カスタムフック `useReconcileState` | `const [theme, setTheme] = useReconcileState(initTheme.current);` |
| **hydration 時に親の状態を優先** | `useEffect` の依存配列に `initTheme.current` を入れる | `useEffect(() => { /* hydrate */ }, [initTheme.current]);` |
| **サーバー側で初期値を埋め込む** | Python スクリプトで `window.__INITIAL_STATE__` を生成 | `window.__INITIAL_STATE__ = {...}` |

### 1. `useRef` で初期値を保持

`useRef` はレンダリング間で値を保持でき、再描画を引き起こさないため、親の初期値を安全に保持できます。  
親が `localStorage` から取得した値を `ref` に格納し、子に渡すことで、子側の `useEffect` が実行される前に初期値が確定します。

### 2. `useReconcileState` カスタムフック

子側で非同期に取得したデータと親から渡された初期値を **reconcile**（調整）するフックです。  
`useState` で状態を管理しつつ、`useEffect` 内で親の初期値が変わった場合に状態を上書きします。  
これにより、子の非同期更新が親の設定を上書きしてしまうリスクを低減します。

### 3. SSR で初期値を埋め込む

サーバー側で初期状態を埋め込むことで、クライアント側の hydration 時に即座に正しい状態を取得できます。  
Python スクリプトで `window.__INITIAL_STATE__` を生成し、HTML 内に埋め込むことで、クライアント側は `useEffect` を待たずに初期状態を取得できます。

## 実装コード

### 1. TypeScript（React） – 親・子コンポーネントとカスタムフック

```tsx
// useReconcileState.ts
import { useState, useEffect } from 'react';

/**
 * 親から渡された初期値と子の非同期更新を調整するフック
 * @param init 初期値（親から渡す）
 */
export function useReconcileState<T>(init: T | null) {
  const [state, setState] = useState<T | null>(init);

  // 親の初期値が変わったら state を上書き
  useEffect(() => {
    if (init !== null) {
      setState(init);
    }
  }, [init]);

  return [state, setState] as const;
}
```

```tsx
// Parent.tsx
import { useEffect, useRef } from 'react';
import Child from './Child';

export default function Parent() {
  // localStorage からテーマを取得
  const initTheme = useRef<string | null>(null);

  useEffect(() => {
    const stored = localStorage.getItem('theme');
    initTheme.current = stored ?? 'light';
  }, []);

  return <Child initTheme={initTheme.current} />;
}
```

```tsx
// Child.tsx
import { useEffect } from 'react';
import { useReconcileState } from './useReconcileState';

interface Props {
  initTheme: string | null;
}

export default function Child({ initTheme }: Props) {
  const [theme, setTheme] = useReconcileState<string>(initTheme);

  // API からテーマを取得（非同期）
  useEffect(() => {
    async function fetchTheme() {
      const res = await fetch('/api/theme');
      const data = await res.json();
      setTheme(data.theme);
    }
    fetchTheme();
  }, [setTheme]);

  return <div className={`theme-${theme}`}>現在のテーマ: {theme}</div>;
}
```

### 2. Python – SSR で初期状態を埋め込む

```python
#

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
