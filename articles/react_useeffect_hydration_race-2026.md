---
title: "React useEffect の非同期ハイドレーション競合を防ぐ設計パターン"
emoji: "⚛️"
type: "tech"
topics: ["react", "typescript", "nextjs", "frontend", "debugging"]
published: true
---

## 背景と課題

React でサーバーサイドレンダリング（SSR）を行う際、**ハイドレーション**（サーバーで生成した HTML をクライアント側で再利用するプロセス）と **非同期データフェッチ** が同時に発生すると、子コンポーネントの `useEffect` が親コンポーネントの遅延状態更新に上書きされることがあります。  
この競合は以下のようなケースで顕著です。

1. **親コンポーネント** が `useEffect` 内で API を呼び出し、取得したデータを `state` にセットする。  
2. **子コンポーネント** はマウント時に `useEffect` で初期化処理（例えばローカルストレージから値を読み込む）を行う。  
3. 親のフェッチが遅延し、子の `useEffect` が先に実行される。  
4. 親がデータをセットした瞬間に子の `state` が上書きされ、期待した初期化が失われる。

このような競合は、UI の一貫性を損ない、ユーザー体験を低下させます。  
そこで、**子コンポーネントのマウント時処理を親の非同期更新から守る設計パターン** を紹介します。

## 解決アーキテクチャ

### 1. `useRef` で「遅延更新」を保持

親コンポーネントは、非同期フェッチの結果を `state` にセットする前に `ref` に保持します。  
`ref` は再レンダリングをトリガーしないため、子コンポーネントの `useEffect` が実行された後でも安全に値を保持できます。

### 2. 子コンポーネントで「状態統合」フックを利用

子コンポーネントは、`useEffect` 内で `ref` の値を確認し、必要に応じて自身の `state` を更新します。  
これにより、親の遅延更新が子の初期化を上書きすることを防げます。

### 3. `useLayoutEffect` でハイドレーション完了を検知

SSR では、ハイドレーションが完了したタイミングで `useLayoutEffect` を実行すると、DOM が確定した状態で副作用を走らせられます。  
親が `state` を更新するタイミングを `useLayoutEffect` で制御し、子の `useEffect` が先に走るようにします。

## 実装コード

### 1. 親コンポーネント（`Parent.tsx`）

```tsx
import React, { useState, useEffect, useRef } from 'react';
import Child from './Child';

type Data = { id: number; value: string };

const Parent: React.FC = () => {
  // SSR で渡された初期データ
  const [data, setData] = useState<Data | null>(null);
  // 非同期フェッチ結果を保持する ref
  const pendingDataRef = useRef<Data | null>(null);

  // サーバーサイドで渡されたデータを state にセット
  useEffect(() => {
    // ここでは仮にサーバーから渡されたデータを取得
    const serverData: Data = { id: 1, value: 'initial' };
    setData(serverData);
  }, []);

  // 非同期フェッチ
  useEffect(() => {
    const fetchData = async () => {
      const response = await fetch('/api/data');
      const json: Data = await response.json();
      // ref に保持しておく
      pendingDataRef.current = json;
    };
    fetchData();
  }, []);

  // 子コンポーネントに ref を渡す
  return (
    <div>
      <h1>Parent Component</h1>
      <Child initialData={data} pendingDataRef={pendingDataRef} />
    </div>
  );
};

export default Parent;
```

### 2. 子コンポーネント（`Child.tsx`）

```tsx
import React, { useState, useEffect } from 'react';

type Data = { id: number; value: string };

interface ChildProps {
  initialData: Data | null;
  pendingDataRef: React.MutableRefObject<Data | null>;
}

const Child: React.FC<ChildProps> = ({ initialData, pendingDataRef }) => {
  const [localData, setLocalData] = useState<Data | null>(initialData);

  // 子のマウント時に初期化処理
  useEffect(() => {
    // 例: ローカルストレージから値を取得
    const stored = localStorage.getItem('childData');
    if (stored) {
      setLocalData(JSON.parse(stored));
    }
  }, []);

  // 親から渡された遅延データがある場合、子の state を上書きしないように統合
  useEffect(() => {
    if (pendingDataRef.current && !localData) {
      // 子がまだ localData を持っていない場合だけ更新
      setLocalData(pendingDataRef.current);
    }
  }, [pendingDataRef.current, localData]);

  return (
    <div>
      <h2>Child Component</h2>
      <pre>{JSON.stringify(localData, null, 2)}</pre>
    </div>
  );
};

export default Child;
```

### 3. サーバー側のデータ生成（Python スクリプト例）

```python
# generate_data.py
import json

def main():
    # サーバーサイドで生成する初期データ
    data = {"id": 1, "value": "server-rendered"}
    with open("public/serverData.json", "w") as f:
        json.dump(data, f)

if __name__ == "__main__":
    main()
```

このスクリプトはビルド時に実行し、`public/serverData.json` に初期データを書き込みます。  
React アプリ側では `fetch('/serverData.json')`

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
