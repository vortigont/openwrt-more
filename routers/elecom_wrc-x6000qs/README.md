# ELECOM WRC-X6000QS router

Creating OpenWrt all-in-UBI layout for Elecom WRC-X6000QS

Upstream pull request [26971](https://github.com/openwrt/openwrt/pull/26971) (pending)

Migration to all-in-ubi is done via specifically crafted transition image.

(owrt-ubi-installer)[https://github.com/vortigont/owrt-ubi-installer] project.

Pre-build images -  (release page)[https://github.com/vortigont/owrt-ubi-installer/releases/tag/wrc-x6000qs_v1]


## Tricks

Unlock bootmenu with serial:
 - connect serial
 - boot, press F-enter when stock fw prompts
 - type `root_mount && /usr/sbin/fw_setenv bootmenu_delay 3`

### switch boot image on OEM firmware:
read - `mstc_persist read bootnum`
write - `mstc_persist write bootnum 1`

### switch boot image on OpenWrt:

```sh
. /lib/upgrade/elecom.sh
mstc_rw_bootnum
```

## Serial cable bug
    https://openwrt.org/toh/sinovoip/bananapi_bpi-r3#serial



## Links

OpenWrt ToH [tech data page](https://openwrt.org/toh/hwdata/elecom/elecom_wrc-x6000qs)

OpenWrt [device page](https://openwrt.org/toh/elecom/wrc-x6000qs#dokuwiki__top)

OpenWRT support (PR)[https://github.com/openwrt/openwrt/pull/22926]

OpenWRT add device [commit](https://git.openwrt.org/openwrt/openwrt/commit/?id=16d159c77837c3d2bb1742051cef11e81d0dc5f9)

[Review](https://taiha.hatenablog.jp/entry/2026/05/04/184001) (JP)

Vendor [page](https://www.elecom.co.jp/products/WRC-X6000QS-G.html)

OEM Stock [firmware](https://www.elecom.co.jp/support/download/network/wireless_lan/wrc-x6000qs/)

