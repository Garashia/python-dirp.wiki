# CLI: `Ver.py`

`Ver.py` は `pyproject.toml` の `version` を更新するための補助スクリプトです。

## 主要オプション

- `--bump {major|minor|patch}`: セマンティックバージョンを増分
- `--set X.Y.Z`: バージョンを直接指定
- `--tag`: `vX.Y.Z` タグを作成
- `--push-tag`: タグを push
- `--gh-release`: `gh` CLI で release 作成
- `--git-sync`: 更新後に `Git.py sync` を呼ぶ
- `--git-push`: `--git-sync` 時に push
- `--dry-run`: 変更せずコマンド表示のみ

## 例

### patch bump

```bash
python Ver.py --bump patch
```

### バージョン直接指定 + タグ push

```bash
python Ver.py --set 0.2.0 --tag --push-tag
```

### bump + commit/push まで一気に

```bash
python Ver.py --bump patch --git-sync --git-push --git-message "chore: bump version"
```
