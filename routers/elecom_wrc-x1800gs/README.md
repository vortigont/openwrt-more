# ELECOM WRC-X1800GS router

Resize OpenWrt MTD/UBI layout for Elecom WRC-X1800GS

Upstream pull request [25478](https://github.com/openwrt/openwrt/pull/25478) (pending)

Release builds with suggested patches:
 - [how-to](resize_mtd_layout.md)
 - prebuild images [v25.12.7](https://github.com/vortigont/openwrt/releases/tag/rel_elecom_v25.12.7)
 - prebuild images [v25.12.6](https://github.com/vortigont/openwrt/releases/tag/rel_elecom_wrc-x1800gs_ubi_v25.12.6)
 - [Build steps](build.md)


## NAND memory chip
```
nand: device found, Manufacturer ID: 0xc2, Chip ID: 0xf1
nand: Macronix MX30LF1G28AD
nand: 128 MiB, SLC, erase size: 128 KiB, page size: 2048, OOB size: 128
```

## Links

OpenWrt ToH [tech data page](https://openwrt.org/toh/hwdata/elecom/elecom_wrc-x1800gs#data_entry)

OpenWrt [device page](https://openwrt.org/toh/elecom/wrc-x1800gs#openwrt_flash_layout)

OpenWRT add device [commit](https://git.openwrt.org/openwrt/openwrt/commit/?id=50ae9337d62ce7991f80436eadf4415179c039d2)

Vendor [firmware](https://www.elecom.co.jp/support/download/network/wireless_lan/wrc-x1800gs/)

HW review [blog 1](https://taiha.hatenablog.jp/entry/2024/06/08/182428)

HW review [blog 2](https://memo205.hatenablog.jp/entry/2024/05/11/011358)


