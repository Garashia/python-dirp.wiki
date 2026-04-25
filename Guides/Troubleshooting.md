# Troubleshooting

## `FileNotFoundError: dirp shared library not found`

共有ライブラリの探索に失敗しています。

対処:

- パッケージと同梱ライブラリの配置を確認
- 必要なら `DIRP_LIB_PATH` で明示指定

```bash
# PowerShell
$env:DIRP_LIB_PATH="C:\path\to\dirp.dll"
```

## `ModuleNotFoundError: No module named 'dirp'`

- 仮想環境とインストール先がずれている可能性
- `python -m pip show py-dirp` で現在環境の導入状態を確認

## `DirpError` が出る

- `line` / `col` を表示して該当DSL位置を修正

```python
try:
    dirp.parse(dsl)
except dirp.DirpError as e:
    print(e.line, e.col, e.code, str(e))
```
