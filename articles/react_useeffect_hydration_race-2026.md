---
title: "React useEffect の非同期ハイドレーション競合を防ぐ設計パターン"
emoji: "⚛️"
type: "tech"
topics: ["react", "typescript", "nextjs", "frontend", "debugging"]
published: true
---

## 背景と課題

React でサーバーサイドレンダリング（SSR）を行う際、**hydrate** でクライアント側に再利用される DOM が生成されます。  
しかし、親コンポーネントが **useEffect** 内で非同期に取得したデータを `localStorage` へ保存し、子コンポーネントが同じデータを `useEffect` で取得してマウント時に処理を行うケースがあります。  
このとき、親の `useEffect` が遅延して完了すると、子の `useEffect` が既に実行済みの状態を上書きしてしまい、**競合** が発生します。

```
Parent   ──> useEffect (async fetch → localStorage)
Child    ──> useEffect (fetch → state update)
```

親が遅れて `localStorage` を更新すると、子は古い状態を保持したまま再レンダリングされ、UI が不整合になることがあります。  
この問題を解決するために、**refs** と **state reconciliation** を組み合わせた設計パターンを紹介します。

## 解決アーキテクチャ

1. **親コンポーネント**  
   - `useRef` で「最新データが格納されているか」をフラグ化。  
   - `useEffect` で非同期取得後、`localStorage` へ保存し、フラグを `true` に設定。  
   - さらに `useState` で「親から子へ渡すデータ」を保持し、子に `props` として渡す。

2. **子コンポーネント**  
   - `useEffect` で `props` を監視し、`localStorage` から取得したデータと比較。  
   - 親から渡されたデータが最新であればそのまま使用し、古いデータが残っている場合は `localStorage` から再取得して状態を更新。  
   - `useRef` で「子側で処理済みか」をフラグ化し、親のフラグが `true` になった時に再同期を行う。

3. **state reconciliation**  
   - 子側で `useEffect` 内に `if (parentRef.current && !childRef.current)` のようにフラグをチェックし、親が更新した後にのみ再同期を実行。  
   - これにより、親の非同期処理が完了するまで子側の処理を保留し、競合を防止します。

## 実装コード

### 1. 親コンポーネント（TypeScript）

```tsx
import React, { useEffect, useRef, useState } from 'react';

interface Data {
  id: number;
  value: string;
}

const ParentComponent: React.FC = () => {
  // 親側で最新データが localStorage に書き込まれたかを示すフラグ
  const isDataSyncedRef = useRef(false);
  const [data, setData] = useState<Data | null>(null);

  // 非同期でデータを取得し、localStorage に保存
  useEffect(() => {
    const fetchData = async () => {
      const response = await fetch('/api/data');
      const json: Data = await response.json();

      // localStorage へ保存
      localStorage.setItem('appData', JSON.stringify(json));
      isDataSyncedRef.current = true; // フラグを true に
      setData(json); // 子へ渡すため state を更新
    };

    fetchData();
  }, []);

  return (
    <div>
      <h1>Parent Component</h1>
      <ChildComponent
        data={data}
        isDataSyncedRef={isDataSyncedRef}
      />
    </div>
  );
};

export default ParentComponent;
```

### 2. 子コンポーネント（TypeScript）

```tsx
import React, { useEffect, useRef } from 'react';

interface Data {
  id: number;
  value: string;
}

interface ChildProps {
  data: Data | null;
  isDataSyncedRef: React.MutableRefObject<boolean>;
}

const ChildComponent: React.FC<ChildProps> = ({ data, isDataSyncedRef }) => {
  // 子側で処理済みかを示すフラグ
  const hasProcessedRef = useRef(false);

  // 子の useEffect でデータ同期を行う
  useEffect(() => {
    // 親がまだ同期していない場合は何もしない
    if (!isDataSyncedRef.current) return;

    // 既に処理済みなら再実行しない
    if (hasProcessedRef.current) return;

    // localStorage から最新データを取得
    const stored = localStorage.getItem('appData');
    if (!stored) return;

    const parsed: Data = JSON.parse(stored);

    // 親から渡された data と比較
    if (!data || data.id !== parsed.id) {
      // ここで子側の state を更新（例: setLocalState(parsed)）
      console.log('Child sync with latest data:', parsed);
    }

    hasProcessedRef.current = true; // 処理済みフラグを立てる
  }, [data, isDataSyncedRef]);

  return <div>Child Component - Data: {data?.value ?? 'loading...'}</div>;
};

export default ChildComponent;
```

### 3. サーバー側のデータ生成（Python）

```python
# server.py
import json
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/api/data')
def get_data():
    # 例: データベースから取得したデータ
    data = {"id": 1, "value": "Hello from server"}
    return jsonify(data)

if __name__ == "__main__":
    app.run(port=5000)
```

> **コメント**  
> - `ParentComponent` は非同期で API からデータを取得し、`localStorage` と `state` に保存します。  
> - `ChildComponent` は親の同期フラグを参照し、親が更新した後にのみ `localStorage` から再取得して状態を更新します。  
> - `hasProcessedRef` により、子側で同じ同期処理が複数回走るのを防止します。

## ハマりやすい注意点

| 項目 | 説明 | 対策 |
|------|------|------|
| **ref の初期化** | `useRef(false)` で初期値を設定しないと `undefined` になることがあります。 | `useRef(false)` で必ず初期値を設定する。 |
| **非同期処理の競合** | 親の `fetch`

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
