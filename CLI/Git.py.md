# CLI: `Git.py`

`Git.py` はローカルの `git add/commit/push` を簡潔に実行する補助スクリプトです。

## サブコマンド

- `status`: `git status -sb` を表示
- `sync`: `add .` -> `commit` -> （任意で）`push`

## `status`

```bash
python Git.py status
```

## `sync`

```bash
python Git.py sync --message "chore: update docs"
```

push 付き:

```bash
python Git.py sync --message "chore: update docs" --push --branch main
```

## 注意

- `sync` は `git add .` を使うため、不要ファイルが含まれないよう事前確認推奨です。
