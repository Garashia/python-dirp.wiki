# API: `dirp`

`dirp` モジュールは以下を公開します。

- `parse(dsl: str) -> list[dict[str, Any]]`
- `parse_file(path: str) -> list[dict[str, Any]]`
- `validate(dsl: str) -> None`
- `build(root: str, dsl: str) -> None`
- `DirpError`

---

## `parse(dsl)`

DSL文字列をパースしてノード配列を返します。

```python
import dirp

nodes = dirp.parse("app{src,bin}")
print(nodes)
```

### 例外

- DSLが不正なとき `DirpError`
- 共有ライブラリ解決失敗時は import 時点で `FileNotFoundError`

---

## `parse_file(path)`

ファイルを UTF-8 で読み込み、`parse()` を実行します。

```python
nodes = dirp.parse_file("./tree.dsl")
```

---

## `validate(dsl)`

`parse()` のラッパーです。成功時は何も返しません。

```python
dirp.validate("app{src,bin}")
```

---

## `build(root, dsl)`

DSLをパースし、`root` 以下にディレクトリを作成します。

```python
dirp.build("./sandbox", "app{src,bin}")
```

### 引数

- `root`: 作成先のルートパス（文字列）
- `dsl`: DSL文字列

### 例外

- DSLエラー: `DirpError`
- ファイルシステムエラー: `DirpError`（内部エラー文言として返る）
