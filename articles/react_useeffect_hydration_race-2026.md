---
title: "React useEffect の非同期ハイドレーション競合を防ぐ設計パターン"
emoji: "⚛️"
type: "tech"
topics: ["react", "typescript", "nextjs", "frontend", "debugging"]
published: true
---

## 背景と課題

React アプリケーションにおいて、サーバーサイドで生成した HTML をクライアント側で再利用する **Hydration** は、初期描画速度を大幅に向上させます。しかし、`useEffect` 内で非同期処理を行う子コンポーネントが、親コンポーネントの **storage hydration**（例: `localStorage` からの復元）が遅延して完了した際に、子コンポーネントの状態が上書きされてしまうケースがあります。  
この競合は、以下のようなシナリオで発生します。

1. 親コンポーネントが `useEffect` で `localStorage` からデータを取得し、`setState` で状態を更新。  
2. 子コンポーネントは自身の `useEffect` で API からデータを取得し、`setState` で状態を更新。  
3. 親の hydration が遅れ、子の API レスポンスが先に来る。  
4. 子が状態を更新した後、親が `setState` を呼び出すと、子の状態が上書きされてしまう。

結果として、子コンポーネントは不正な状態を表示したり、UI が壊れたりします。  
この問題を解決するために、**ref と state reconciliation** を組み合わせた設計パターンを紹介します。

## 解決アーキテクチャ

### 1. `useRef` で「最新の親状態」を保持

`useRef` はレンダリング間で値を保持できるため、親の状態が更新されても子はその値を参照できます。  
親は `useEffect` 内で `localStorage` から取得した値を `ref.current` に格納し、子に渡すことで競合を回避します。

### 2. 子側で「状態の差分を検知」し、必要に応じて更新

子は自身の状態と親から渡された `ref` を比較し、差分があれば `setState` を呼び出します。  
この差分検知は `useEffect` の依存配列に `ref.current` を含めることで実現します。

### 3. `useEffect` の依存配列を厳密に管理

親と子の両方で `useEffect` の依存配列を正しく設定し、不要な再実行を防ぎます。  
特に子側では `ref.current` の変更のみを監視し、親の状態更新が子に影響しないようにします。

### 4. サーバーサイドでの **Hydration** を同期的に行う

サーバー側では、`localStorage` ではなく **Cookie** や **Session** から初期状態を取得し、クライアントに渡すことで、Hydration の遅延を最小化します。  
Python の Django などを例に、サーバー側での初期化コードを示します。

## 実装コード

### 1. 親コンポーネント（TypeScript）

```tsx
import React, { useEffect, useRef, useState } from 'react';
import Child from './Child';

interface ParentState {
  userId: string | null;
  theme: string;
}

const Parent: React.FC = () => {
  const [state, setState] = useState<ParentState>({ userId: null, theme: 'light' });
  const stateRef = useRef<ParentState>(state); // 最新状態を保持

  // localStorage からの hydration
  useEffect(() => {
    const storedUserId = localStorage.getItem('userId');
    const storedTheme = localStorage.getItem('theme');

    // 取得した値で状態を更新
    setState(prev => ({
      userId: storedUserId ?? prev.userId,
      theme: storedTheme ?? prev.theme,
    }));
  }, []);

  // state が更新されたら ref も更新
  useEffect(() => {
    stateRef.current = state;
  }, [state]);

  return (
    <div>
      <h1>Parent Component</h1>
      <p>User ID: {state.userId}</p>
      <p>Theme: {state.theme}</p>
      {/* 子に ref を渡す */}
      <Child parentStateRef={stateRef} />
    </div>
  );
};

export default Parent;
```

### 2. 子コンポーネント（TypeScript）

```tsx
import React, { useEffect, useState } from 'react';

interface ChildProps {
  parentStateRef: React.MutableRefObject<{
    userId: string | null;
    theme: string;
  }>;
}

const Child: React.FC<ChildProps> = ({ parentStateRef }) => {
  const [data, setData] = useState<string>('Loading...');

  // API からデータを取得
  useEffect(() => {
    let isMounted = true;
    fetch('/api/data')
      .then(res => res.json())
      .then(json => {
        if (isMounted) setData(json.message);
      });
    return () => { isMounted = false; };
  }, []);

  // 親の ref が更新されたら差分を検知して状態を更新
  useEffect(() => {
    const parentState = parentStateRef.current;
    // 例: 親の userId が変わったら子のデータをリセット
    if (parentState.userId !== null) {
      setData(`User ${parentState.userId} のデータ`);
    }
  }, [parentStateRef.current.userId]); // ref の変更を監視

  return (
    <div>
      <h2>Child Component</h2>
      <p>{data}</p>
    </div>
  );
};

export default Child;
```

### 3. サーバーサイド（Python / Django）での初期化例

```python
# views.py
from django.http import JsonResponse
from django.shortcuts import render

def index(request):
    # Cookie から初期状態を取得
    user_id = request.COOKIES.get('user_id')
    theme = request.COOKIES.get('theme', 'light')
    context = {
        'initial_state': {
            'userId': user_id,
            'theme': theme,
        }
    }
    return render(request, 'index.html', context)
```

```html
<!-- index.html -->
<script>
  // サーバーから渡された初期状態をグローバルに設定
  window.__INITIAL_STATE__ = {{

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
