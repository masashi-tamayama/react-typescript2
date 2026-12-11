# react-typescript2

React のコンポーネントと API 通信に TypeScript で型を付ける練習として作成した学習用アプリです。
[JSONPlaceholder](https://jsonplaceholder.typicode.com/) の API から TODO 一覧を取得して表示します。

## 機能

- ユーザーのプロフィール（名前・趣味）を表示
- 「データ取得」ボタンで `GET /todos` を呼び出し、TODO 一覧を表示
- 各 TODO に完了 / 未完了のマーク（[完] / [未]）を付けて表示
- props で文字色・文字サイズを受け取るテキストコンポーネント

## 学んだこと

- `FC<Props>` で props に型を付けたコンポーネントの書き方
- `type` で TODO やユーザーの型を定義して使い回す方法
- `useState<Array<TodoType>>` のように state に型を付ける方法
- axios のジェネリクスでレスポンスに型を付ける方法
- `Omit` で既存の型から不要なプロパティ（`id`）を除く方法
- オプショナルなプロパティ（`hobbies?`）とオプショナルチェーン（`?.`）

## 使用技術

- React 18
- TypeScript
- axios
- Create React App（react-scripts）
- CodeSandbox で作成

## 構成

```
src/
├── App.tsx            データ取得と画面全体
├── Todo.tsx           TODO 1 件の表示
├── UserProfile.tsx    ユーザープロフィール
├── Text.tsx           色とサイズを props で受け取るテキスト
└── types/
    ├── todo.tsx       TODO の型
    └── user.ts        ユーザーの型
```

## 使い方

```bash
npm install
npm start
```

ブラウザで `http://localhost:3000/` を開きます。
