# Examples: Basic

## 1) 文字列DSLをパース

```python
import dirp

dsl = "app{src{api,core},bin}"
nodes = dirp.parse(dsl)
print(nodes)
```

## 2) ファイルからパース

```python
import dirp

nodes = dirp.parse_file("./tree.dsl")
print(nodes)
```

## 3) 構造を作成

```python
import dirp

dsl = "app{src{api,core},bin}"
dirp.build("./sandbox", dsl)
```

## 4) バリデーションだけ

```python
import dirp

dirp.validate("app{src,bin}")
```
