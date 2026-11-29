# Install
```bash
brew install chezmoi
```

# Init
```bash
chezmoi init ywake
make copy
chezmoi apply
```

# chezmoi usage
```bash
# 追加
chezmoi add ~/.new_dotfile

# 確認
chezmoi status

# 適用
chezmoi apply
```



---

# MacOS Setup
```bash
curl -OL https://l.drdng.dev/mac-setup.py
MAC=AlmondoMac python3 mac-setup.py  # ywake/homeにあるMacのフォルダ名
```
