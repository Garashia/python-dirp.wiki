# python-dirp Wiki

`import dirp` で使えるAPIだけをまとめたトップページです。

## Quick Start

```python
import dirp

nodes = dirp.parse("app{src,bin}")
dirp.build("./sandbox", "app{src,bin}")
```

## 目次

### API

- [API-dirp](API-dirp)
- [API-DirpError](API-DirpError)
- [Error-Reference](Error-Reference)

### OS Notes

- [OS-Common](os/common)
- [OS-Windows](os/windows)
- [OS-Linux](os/linux)
- [OS-macOS](os/macos)
