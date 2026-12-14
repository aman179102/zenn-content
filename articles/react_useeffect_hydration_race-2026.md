---
title: "React useEffect の非同期ハイドレーション競合を防ぐ設計パターン"
emoji: "⚛️"
type: "tech"
topics: ["react", "typescript", "nextjs", "frontend", "debugging"]
published: true
---

## 背景と課題

サーバーサイドレンダリング（SSR）で生成した HTML をクライアントに渡し、React が再度マウントする際に **hydrate** という処理が行われます。  
この時点で `useEffect` が実行されるタイミングは、DOM が既にマウントされた後です。  
しかし、親コンポーネントが **ローカルストレージ** などから非同期にデータを取得し、子コンポーネントに渡すケースでは、以下のような競合が発生します。

1. **子コンポーネント** が `useEffect` で初期化処理を実行し、状態を更新する。  
2. **親コンポーネント** が遅延してローカルストレージからデータを取得し、子に渡す。  
3. 親から渡されたデータが子の `useEffect` で上書きされ、子の初期化結果が消えてしまう。

この競合は「**非同期ハイドレーション競合**」と呼ばれ、ユーザー体験を損ねる原因となります。  
特に、子コンポーネントが **マウント時に副作用**（API 呼び出しや DOM 操作）を行う場合、親からの遅延データで上書きされると、意図しない状態遷移が起きます。

## 解決アーキテクチャ

### 1. `useRef` で「待機中の状態」を保持

子コンポーネントは、`useEffect` 内で取得したデータを `state` にセットする前に、**ref** に一時保存します。  
親からのデータが遅れて到着した際に、ref の値と比較し、差分があれば `state` を更新します。これにより、子の初期化結果が消えることを防げます。

```ts
const pendingStateRef = useRef<YourState | null>(null);
```

### 2. `useLayoutEffect` で同期的に DOM を更新

`useLayoutEffect` はブラウザが描画する前に実行されるため、子の初期化と親からのデータ更新を **同期的** に処理できます。  
親からのデータが到着した際に `useLayoutEffect` で ref と state を再調整します。

### 3. `useEffect` の依存配列に `hydrationKey` を追加

親がローカルストレージからデータを取得した際に、**hydrationKey**（例：`lastUpdated`）を更新し、子の `useEffect` を再実行させます。  
これにより、親からのデータが確実に子に反映されます。

### 4. 状態の「リコンシリエーション」ロジック

```ts
const reconcileState = (newData: YourState) => {
  // 既存 state と比較し、差分のみを更新
  setState(prev => ({
    ...prev,
    ...newData,
  }));
};
```

## 実装コード

### TypeScript（React コンポーネント）

```tsx
import React, { useState, useEffect, useLayoutEffect, useRef } from 'react';

// 子コンポーネントの props
interface ChildProps {
  initialData: YourState; // SSR で渡された初期データ
  hydrationKey: string;   // 親から渡される更新キー
}

// 子コンポーネント
const ChildComponent: React.FC<ChildProps> = ({ initialData, hydrationKey }) => {
  const [state, setState] = useState<YourState>(initialData);
  const pendingStateRef = useRef<YourState | null>(null);

  // ① SSR で渡されたデータを一時保存
  useEffect(() => {
    pendingStateRef.current = initialData;
  }, [initialData]);

  // ② 親からのデータ更新を検知し、state をリコンシリエーション
  useLayoutEffect(() => {
    // 親から渡された hydrationKey が変わったら再調整
    if (hydrationKey) {
      const newData

---

### まとめ・著者について

最後まで読んでいただきありがとうございます！
日々のシステム開発やAIパイプラインの知見は GitHub やポートフォリオでも公開しています。

- **GitHub**: [@aman179102](https://github.com/aman179102)
- **Portfolio**: [aman179102.netlify.app](https://aman179102.netlify.app)
