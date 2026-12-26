---
title: "React useEffect の非同期ハイドレーション競合を防ぐ設計パターン"
emoji: "⚛️"
type: "tech"
topics: ["react", "typescript", "nextjs", "frontend", "debugging"]
published: true
---

## 背景と課題

React でサーバーサイドレンダリング（SSR）を行う際、**ハイドレーション**（サーバーで生成した HTML をクライアント側で再利用する処理）と **非同期データ取得** が同時に走ると、子コンポーネントの `useEffect` が予期せぬタイミングで実行されることがあります。  
典型的なケースは次のようになります。

1. **親コンポーネント** が `useEffect` 内で API からデータを取得し、`setState` で状態を更新する。  
2. **子コンポーネント** はその状態を受け取り、`useEffect` で DOM 操作や外部ライブラリの初期化を行う。  
3. SSR で生成した HTML がクライアントに渡され、**ハイドレーション** が完了した直後に親コンポーネントの状態が更新される。  
4. 子コンポーネントの `useEffect` が再度走り、既に初期化済みの外部ライブラリを再初期化してしまう。

この競合は UI のちらつきやパフォーマンス低下、予期しない副作用を招きます。  
そこで、**親の遅延ハイドレーションが子のマウント時副作用を上書きしない** 設計パターンを紹介します。

## 解決アーキテクチャ

### 1. `useRef` で初期値を保持

`useRef` はレンダリング間で値を保持できるので、ハイドレーション時に渡された初期状態を一時的に保存します。  
親コンポーネントは `useEffect` 内でデータ取得後、`ref.current` を更新し、子コンポーネントへは `ref.current` を渡します。  
子は `ref.current` が変わったら `useEffect` を再実行し、既に初期化済みの状態を再利用します。

### 2. `useLayoutEffect` で同期的に DOM を更新

`useLayoutEffect` はブラウザが描画する前に実行されるため、**ハイドレーション** と **副作用** のタイミングを合わせやすくなります。  
親がデータ取得後に `useLayoutEffect` で状態を更新し、子は `useLayoutEffect` で外部ライブラリを初期化します。

### 3. 状態の再調整（Reconciliation）

親が取得したデータとハイドレーション時に渡された初期状態が不一致の場合、**状態の再調整** を行います。  
具体的には、親が `useEffect` で取得したデータを `ref.current` と比較し、差分があれば `setState` で更新します。  
こうすることで、子コンポーネントは常に最新の状態を受け取り、競合を防げます。

## 実装コード

### 1. TypeScript（React）: 親・子コンポーネント

```tsx
// Parent.tsx
import React, { useState, useEffect, useRef, useLayoutEffect } from 'react';
import Child from './Child';

interface Data {
  id: number;
  value: string;
}

export default function Parent() {
  // SSR で渡された初期データ
  const initialData: Data | null = (window as any).__INITIAL_DATA__ ?? null;

  // ref で初期値を保持
  const dataRef = useRef<Data | null>(initialData);

  // state で UI を制御
  const [data, setData] = useState<Data | null>(initialData);

  // 非同期データ取得
  useEffect(() => {
    async function fetchData() {
      const res = await fetch('/api/data');
      const json: Data = await res.json();

      // ref と state を同期
      if (dataRef.current?.id !== json.id) {
        dataRef.current = json;
        setData(json);
      }
    }
    fetchData();
  }, []);

  // 子に ref.current を渡す
  return <Child data={dataRef.current} />;
}
```

```tsx
// Child.tsx
import React, { useLayoutEffect, useRef } from 'react';

interface Props {
  data: { id: number; value: string } | null;
}

export default function Child({ data }: Props) {
  const libRef = useRef<HTMLElement | null>(null);

  // 外部ライブラリ（例: Chart.js）の初期化
  useLayoutEffect(() => {
    if (!data) return;

    // 既に初期化済みなら再初期化しない
    if (!libRef.current) {
      libRef.current = document.createElement('canvas');
      document.body.appendChild(libRef.current);
      // Chart.js などの初期化コード
      // new Chart(libRef.current, { data: { labels: [...], datasets: [...] } });
    } else {
      // データが更新されたら再描画
      // libRef.current.chartInstance.update();
    }
  }, [data]);

  return <div>データ ID: {data?.id ?? 'loading...'}</div>;
}
```

### 2. Python（サーバー側）: 初期状態生成

```python
# generate_initial_state.py
import json
from pathlib import Path

def fetch_initial_data():
    # 実際は DB から取得
    return {"id": 42, "value": "初期値"}

def main():
    data = fetch_initial_data()
    # クライアント側で読み込むためのスクリプトを生成
    script = f"window.__INITIAL_DATA__ = {json.dumps(data)};"
    Path("public/initial-data.js").write_text(script)

if __name__ == "__main__":

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
