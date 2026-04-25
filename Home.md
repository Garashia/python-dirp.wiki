# python-dirp Wiki

このWikiは `py-dirp` の運用メモをまとめる場所です。

## 概要

- パッケージ名: `py-dirp`
- import 名: `dirp`
- Go 共有ライブラリを Python からラップして利用
- 対応プラットフォーム: Windows / Linux / macOS

## 公開フロー（現行）

`Publish PyPI` ワークフローで以下を実行します。

1. 各OSで wheel をビルド
2. wheel のスモークテスト
3. sdist をビルド
4. TestPyPI / PyPI へ公開

## バージョン更新

`Ver.py` を使って `pyproject.toml` のバージョンを更新します。

例:

```bash
python Ver.py --bump patch
python Ver.py --set 0.2.0
```

## Git 操作補助

`Git.py` を使うと add/commit/push をまとめて実行できます。

例:

```bash
python Git.py status
python Git.py sync --message "chore: update workflow" --push --branch main
```

## よくある詰まりどころ

- wheel install で shell ごとの glob 展開差分に注意
- Linux wheel のタグ（manylinux）と auditwheel の整合に注意
- 配布前に `dist` をクリーンにして古い成果物混入を防ぐ
