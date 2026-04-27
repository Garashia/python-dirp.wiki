# OS Common

全OS共通の `dirp` 利用メモです。

## 共有ライブラリ解決

- 既定ではパッケージ同梱ライブラリを探索
- 必要なら `DIRP_LIB_PATH` で明示指定

## Python バージョン

- wheel が用意されている Python バージョンなら Go 不要
- wheel が無い場合は sdist ビルドとなり Go が必要になる可能性あり

## エラー確認

- DSLエラーは `DirpError` の `line` / `col` で位置確認
- `FileNotFoundError` はライブラリ配置/環境変数を確認
