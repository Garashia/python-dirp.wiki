# OS Windows

## 想定環境

- Windows x64
- Python 3.11 系で wheel 提供時は Go 不要

## PowerShell 例

```powershell
python -m pip install py-dirp
python -c "import dirp; print(dirp.parse('app{src,bin}'))"
```

## 共有ライブラリ手動指定

```powershell
$env:DIRP_LIB_PATH = "C:\path\to\dirp.dll"
python your_script.py
```

## よくある点

- 仮想環境の取り違えで `ModuleNotFoundError` になりやすい
