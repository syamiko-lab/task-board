# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

タスク管理ボードアプリケーション。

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
