# Error Reference

`dirp` 利用時に遭遇しやすいエラーと対処をまとめます。

## 1) `DirpError`（DSLパース/ビルド系）

### 代表フィールド

- `message`: 人間向け説明
- `code`: 失敗コード
- `category`: エラー分類
- `line` / `col`: DSL上の位置
- `pos`: 文字列オフセット

### ハンドリング例

```python
import dirp

try:
    dirp.parse("app{src,,bin}")
except dirp.DirpError as e:
    print("message:", str(e))
    print("code/category:", e.code, e.category)
    print("line/col/pos:", e.line, e.col, e.pos)
```

### よくある原因

- DSLのカンマや波括弧の不整合
- 不正なノード記法

---

## 2) `FileNotFoundError`（共有ライブラリ解決失敗）

典型メッセージ:

- `dirp shared library not found ...`
- `DIRP_LIB_PATH not found ...`

### 対処

- パッケージに `.dll/.so/.dylib` が同梱されているか確認
- 必要に応じて `DIRP_LIB_PATH` を指定

PowerShell例:

```powershell
$env:DIRP_LIB_PATH = "C:\path\to\dirp.dll"
python your_script.py
```

---

## 3) `ModuleNotFoundError: No module named 'dirp'`

### 対処

- 仮想環境が正しいか確認
- 同じ `python` に対してインストールされているか確認

```bash
python -m pip show py-dirp
python -c "import dirp; print(dirp.__file__)"
```

---

## 4) ビルド系（CI）での失敗

`cibuildwheel` / `auditwheel` のエラーは、wheel構造（purelib/platlib）やタグ整合が原因になりやすいです。

### 見るポイント

- 失敗ステップ: `Build wheel` / `Repairing wheel` / `Publish`
- wheel名タグ: `manylinux`, `win_amd64`, `macosx_*`
- エラーメッセージ中のキーワード: `unsupported platform tag`, `purelib`, `auditwheel`
