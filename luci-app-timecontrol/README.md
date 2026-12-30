1.1.3  
Sep 7, 2026 10:36  
https://github.com/coolsnowwolf/luci/tree/openwrt-25.12/applications/luci-app-timecontrol  

修改处：  
```
/luci-app-timecontrol/Makefile
# include ../../luci.mk
include $(TOPDIR)/feeds/luci/luci.mk

/luci-app-timecontrol/luasrc/controller/timecontrol.lua
entry({"admin", "services"}, firstchild(), "Services", 44).dependent = false
control -> services
Control -> Services

/luci-app-timecontrol/luasrc/view/timecontrol/index.htm
control -> services
```
