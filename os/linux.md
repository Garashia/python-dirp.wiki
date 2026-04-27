# OS Linux

## 想定環境

- Linux x86_64
- manylinux wheel が公開されている版なら Go 不要

## インストール確認

```bash
python -m pip install -v py-dirp
```

ログ中で `.whl` が取得されれば Go 不要、`tar.gz` なら sdist で Go が必要になる可能性があります。

## 実行確認

```bash
python -c "import dirp; print(dirp.parse('app{src,bin}'))"
```
