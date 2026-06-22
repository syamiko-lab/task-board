# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

React + Vite で構築したタスク管理ボードアプリケーション。

## コマンド

```bash
npm install       # 依存パッケージをインストール
npm run dev       # 開発サーバー起動 (http://localhost:5173)
npm run build     # 本番ビルド (dist/ に出力)
npm run preview   # ビルド結果をローカルでプレビュー
```

## アーキテクチャ

```
src/
  main.jsx        # エントリーポイント、React DOM のマウント
  App.jsx         # ルートコンポーネント（TaskBoard を呼び出すだけ）
  TaskBoard.jsx   # タスク一覧・追加・完了切替・削除の全ロジックと UI
  TaskBoard.css   # TaskBoard 専用スタイル
  index.css       # グローバルスタイル（body・リセット）
```

状態管理はすべて `TaskBoard.jsx` の `useState` で完結しており、外部ライブラリは使用していない。
タスクは `{ id, text, done }` オブジェクトの配列として保持する。

## Git 運用ルール

**コードを変更するたびに、必ず以下の手順で GitHub にプッシュすること。**

```bash
git add <変更ファイル>
git commit -m "変更内容を簡潔に説明するメッセージ"
git push origin <現在のブランチ名>
```

- `git add .` や `git add -A` は避け、変更したファイルを明示的に指定する
- コミットメッセージは変更の「なぜ」を中心に書く
- プッシュは変更のたびに行い、まとめてプッシュしない
- `main` / `master` ブランチへの `force push` は禁止
- フックを `--no-verify` でスキップしない
