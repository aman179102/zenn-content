---
title: "React useEffectで非同期ハイドレーション競合を防ぐ設計パターン"
emoji: "⚛️"
type: "tech"
topics: ["react", "typescript", "nextjs", "frontend", "debugging"]
published: true
---

## 背景と課題

React でサーバーサイドレンダリング（SSR）とクライアントサイドハイドレーションを組み合わせる際、`useEffect` 内で非同期に取得したデータを state にセットすると、**親コンポーネントのハイドレーションが遅れた結果、子コンポーネントの `useEffect` が上書きされてしまう** という競合が発生します。  
この競合は以下のようなケースで顕著です。

1. **親が SSR で初期状態を持ち、クライアント側で再フェッチ**  
   - SSR で取得した値を `props` として渡すが、クライアント側で同じ API を再度呼び出し、結果を `useState` にセットする。  
2. **子が親から渡された値を `useEffect` で加工して表示**  
   - 親の状態が更新されるタイミングと子の `useEffect` が実行されるタイミングがずれると、子の加工結果が古い状態に基づいてしまう。

こうした競合は UI の一貫性を失わせ、デバッグが難しくなるため、**「親のハイドレーションが遅れた際に子の `useEffect` が正しいデータで実行される」** ことを保証する設計パターンが必要です。

## 解決アーキテクチャ

### 1. `useRef` で「最新の親状態」を保持

- 親コンポーネントは `useRef` を使い、**常に最新の状態**を参照できるようにします。  
- 子コンポーネントは `props` ではなく、親から渡された `ref` を読み取り、`useEffect` 内で参照します。  
- これにより、親が再ハイドレーションした際に `ref.current` が更新され、子はその値を即座に取得できます。

### 2. `useEffect` の依存配列に `ref.current` を入れない

- `ref.current` は変更検知ができないため、依存配列に入れずに **`useEffect` を一度だけ実行**します。  
- その後、子は `ref.current` を直接参照し、必要に応じて `setState` で再レンダリングします。

### 3. ステートの「再調整」ロジック

- 子が `useEffect` 内で加工した結果を state にセットする際、**親から渡された最新値と照合**します。  
- もし親の値が更新されていれば、子は再計算を行い、state を更新します。  
- これにより、親のハイドレーション遅延による古い値の上書きを防げます。

## 実装コード

### ① 親コンポーネント（TypeScript）

```tsx
import React, { useState, useEffect, useRef } from 'react';
import Child from './Child';

type Data = { id: number; value: string };

const Parent: React.FC = () => {
  // SSR で渡された初期データ
  const [data, setData] = useState<Data | null>(null);
  // 最新のデータを保持する ref
  const dataRef = useRef<Data | null>(null);

  // クライアント側で再フェッチ
  useEffect(() => {
    async function fetchData() {
      const res = await fetch('/api/data');
      const json: Data = await res.json();
      setData(json);          // state 更新
      dataRef.current = json; // ref も更新
    }
    fetchData();
  }, []);

  // ref を子へ渡す
  return (
    <div>
      <h1>Parent Component</h1>
      <Child dataRef={dataRef} />
    </div>
  );
};

export default Parent;
```

### ② 子コンポーネント（TypeScript）

```tsx
import React, { useState, useEffect } from 'react';

type Data = { id: number; value: string };

interface ChildProps {
  dataRef: React.MutableRefObject<Data | null>;
}

const Child: React.FC<ChildProps> = ({ dataRef }) => {
  const [processed, setProcessed] = useState<string>('');

  // 子は ref を直接参照し、useEffect は一度だけ実行
  useEffect(() => {
    const currentData = dataRef.current;
    if (!currentData) return;

    // データ加工（例: 大文字化）
    const newProcessed = currentData.value.toUpperCase();

    // 親の最新データと照合し、差分があれば state を更新
    if (newProcessed !== processed) {
      setProcessed(newProcessed);
    }
  }, []); // 依存配列は空

  return (
    <div>
      <h2>Child Component</h2>
      <p>Processed Value: {processed}</p>
    </div>
  );
};

export default Child;
```

### ③ サーバー側（Python）: 初期データ生成例

```python
# server.py
import json
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/api/data')
def get_data():
    # ここで DB から取得したデータを返す
    data = {"id": 1, "value": "initial data"}
    return jsonify(data)

if __name__ == "__main__":
    app.run(debug=True)
```

> **コメント**  
> - `get_data` はクライアント側でフェッチされるエンドポイントです。  
> - SSR 時に同じデータを取得し、`props` として渡す想定です。

## ハマりやすい注意点

| 項目 | 注意点 | 対策 |
|------|--------|------|
| **ref の初期化** | SSR で渡したデータを `ref.current` に設定し忘れると、子は `null` を参照してしまう。 | 親の `useEffect` 直前に `dataRef.current = data;` を設定する。 |
| **依存配列** | `useEffect` に `dataRef.current` を入れると、ref の変更で再実行されず、古い値を使い続ける。 | 依存配列は空にし、ref を直接参照する。 |
| **非同期フェッチの競合** | 親が複数回フェッチを行うと、子が古いフェッチ結果で上書きされる。 | フェッチ時に `AbortController

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
