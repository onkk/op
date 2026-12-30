# OP(OpenWrt Packages)
Packages for OpenWrt

sed -i '1i src-git op https://github.com/onkk/op.git' feeds.conf.default

```
./scripts/feeds clean
./scripts/feeds update -a
./scripts/feeds install -a
```
