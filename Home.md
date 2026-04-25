# python-dirp Wiki

`py-dirp` の関数リファレンスと使い方を整理したトップページです。

## Quick Start

```python
import dirp

nodes = dirp.parse("app{src,bin}")
dirp.build("./sandbox", "app{src,bin}")
```

## 目次

### API

- [API-dirp](API/dirp)
- [API-DirpError](API/DirpError)

### CLI / Tooling

- [CLI-Ver.py](CLI/Ver.py)
- [CLI-Git.py](CLI/Git.py)

### Guides

- [Examples-Basic](Examples/Basic)
- [Troubleshooting](Guides/Troubleshooting)
