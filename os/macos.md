# OS macOS

## 想定環境

- Apple Silicon (`arm64`) を主対象
- 対応 wheel がある Python バージョンでは Go 不要

## インストール例

```bash
python -m pip install py-dirp
python -c "import dirp; print(dirp.parse('app{src,bin}'))"
```

## 補足

- Intel Mac は配布 wheel の有無で挙動が変わります
- wheel が無い場合は sdist 経由で Go が必要になる可能性があります
