# API: `DirpError`

`DirpError` は DSL パースや build の失敗を表す例外です。

## 属性

- `message` (`str`): エラーメッセージ
- `code` (`str | None`): エラーコード
- `category` (`str | None`): エラーカテゴリ
- `pos` (`int | None`): 文字列位置
- `line` (`int | None`): 行番号（1始まり）
- `col` (`int | None`): 列番号（1始まり）

## 使用例

```python
import dirp

try:
    dirp.parse("app{src,,bin}")
except dirp.DirpError as e:
    print("message:", str(e))
    print("code:", e.code)
    print("line/col:", e.line, e.col)
```

## メモ

- `line` / `col` は DSL 入力をIDE表示へつなぐ用途に便利です。
