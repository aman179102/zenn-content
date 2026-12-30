---
title: "React useEffect の非同期ハイドレーション競合を防ぐ設計パターン"
emoji: "⚛️"
type: "tech"
topics: ["react", "typescript", "nextjs", "frontend", "debugging"]
published: true
---

## 背景と課題
React でサーバーサイドレンダリング（SSR）を行う際、**親コンポーネント**が API からデータを取得して状態を更新し、**子コンポーネント**がそのデータを受け取って `useEffect` を実行します。  
しかし、親側のデータ取得が遅延すると、子コンポーネントの `useEffect` が **初期レンダリング時**に実行され、古い状態で副作用が走ってしまうことがあります。  
この「非同期ハイドレーション競合」は、以下のような問題を引き起こします。

| 問題 | 影響 |
|------|------|
| 子コンポーネントの `useEffect` が古いデータで走る | UI が不整合になる、API 呼び出しが重複する |
| 親の状態更新が子に反映されない | データの整合性が失われる |
| デバッグが難しい | 競合箇所を特定できない |

## 解決アーキテクチャ
競合を防ぐために、以下の設計パターンを採用します。

1. **`useRef` で最新データを保持**  
   親コンポーネントが取得したデータを `ref` に保存し、子コンポーネントからも参照できるようにします。  
   `ref` は再レンダリングを引き起こさないため、状態の更新と副作用の実行を分離できます。

2. **状態と `ref` の** **reconciliation**  
   子コンポーネントは `useEffect` 内で `ref.current` と `state` を比較し、差分がある場合のみ状態を更新します。  
   これにより、親側の遅延更新が子側に正しく反映され、古い副作用が走ることを防げます。

3. **`useLayoutEffect` で同期的に DOM を更新**  
   必要に応じて `useLayoutEffect` を使い、ブラウザが描画する前に DOM を更新します。  
   ただし、`useLayoutEffect` はサーバーサイドで実行されないため、SSR では `useEffect` を併用します。

4. **カスタムフックでロジックを抽象化**  
   `useHydratedState` のようなフックを作成し、親子間のデータ同期ロジックを再利用可能にします。

## 実装コード
以下に、親コンポーネントと子コンポーネントの実装例を示します。  
TypeScript を使用し、コメントで主要なポイントを解説します。

### 1. 親コンポーネント（`Parent.tsx`）

```tsx
import React, { useState, useEffect, useRef } from 'react';
import Child from './Child';

type Data = {
  id: number;
  value: string;
};

const Parent: React.FC = () => {
  // SSR で渡された初期データ
  const [data, setData] = useState<Data | null>(null);
  // 最新データを保持する ref
  const dataRef = useRef<Data | null>(null);

  // サーバーサイドで取得したデータを hydrate
  useEffect(() => {
    // ここでは fetch で API から取得する想定
    fetch('/api/data')
      .then((res) => res.json())
      .then((fetched: Data) => {
        // ref に最新データをセット
        dataRef.current = fetched;
        // 状態を更新して子へ渡す
        setData(fetched);
      });
  }, []);

  return (
    <div>
      <h1>Parent Component</h1>
      {/* 子に ref とデータを渡す */}
      <Child data={data} dataRef={dataRef} />
    </div>
  );
};

export default Parent;
```

### 2. 子コンポーネント（`Child.tsx`）

```tsx
import React, { useEffect, useState } from 'react';

type Data = {
  id: number;
  value: string;
};

type Props = {
  data: Data | null;
  dataRef: React.MutableRefObject<Data | null>;
};

const Child: React.FC<Props> = ({ data, dataRef }) => {
  const [localData, setLocalData] = useState<Data | null>(data);

  // dataRef と localData を比較し、差分があれば更新
  useEffect(() => {
    if (dataRef.current && dataRef.current !== localData) {
      setLocalData(dataRef.current);
    }
  }, [dataRef.current]);

  // localData が更新されたら副作用を実行
  useEffect(() => {
    if (!localData) return;

    // 例: localData を使って API を呼び出す
    console.log('Child effect: ', localData.value);
    // ここに実際の副作用処理を書く
  }, [localData]);

  return (
    <div>
      <h2>Child Component</h2>
      {localData ? (
        <p>Data: {localData.value}</p>
      ) : (
        <p>Loading...</p>
      )}
    </div>
  );
};

export default Child;
```

### 3. カスタムフック（`useHydratedState.ts`）

```ts
import { useState, useEffect, useRef } from 'react';

/**
 * useHydratedState
 * SSR で渡された初期値を hydrate し、親からの更新を ref で追跡するフック
 */
export function useHydratedState<T>(initial: T) {
  const [state, setState] = useState<T>(

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
