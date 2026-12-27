## Build backported all-in-ubi layout for OpenWrt "25.12.x"

Bulding [v25.12.7](https://github.com/vortigont/openwrt/tree/elecom_v25.12.7)

```sh
## Elecom WRC-X6000QS
export owrtver="25.12.7"
export owrttgt_main="mediatek"
export owrttgt_sub="filogic"
export owrttgt="${owrttgt_main}/${owrttgt_sub}"
export owrdevice="elecom_wrc-x6000qs-ubi"

git clone --depth 1 -b elecom_v25.12.7  https://github.com/vortigont/openwrt.git

# fetch default configs
wget -O .config https://downloads.openwrt.org/releases/${owrtver}/targets/${owrttgt}/config.buildinfo
wget -O feeds.conf https://downloads.openwrt.org/releases/${owrtver}/targets/${owrttgt}/feeds.buildinfo

# replace feeds with branch version instead of release tag (optional)
sed -i -E 's/(.*)git.+$/\1git;openwrt-25.12/g' feeds.conf

# Add Amnesia feed (optional)
# https://2grey.github.io/awg-openwrt/25.12.6/mediatek/filogic/
# echo "src-git awg-openwrt https://github.com/2Grey/awg-openwrt.git" >> ./feeds.conf

# update/install feeds
./scripts/feeds update -a && ./scripts/feeds install -a
```

Device configuration

```sh
echo "CONFIG_TARGET_${owrttgt_main}_${owrttgt_sub}_DEVICE_${owrdevice}=y" >> .config
```

(optional Amnezia)
```sh
echo 'CONFIG_PACKAGE_amneziawg-tools=y' >> .config
echo 'CONFIG_PACKAGE_kmod-amneziawg=y' >> .config
echo 'CONFIG_PACKAGE_luci-proto-amneziawg=y' >> .config
```

If you just need fw images w/o ImageBuilder and SDK, ommit heavy parts
```sh
sed -i -E '/^CONFIG_(BUILDBOT|ALL_NONSHARED|SDK|SDK_LLVM_BPF|IB|MAKE_TOOLCHAIN|COLLECT_KERNEL_DEBUG|JSON_CYCLONEDX_SBOM)=/d' .config
```

exclude unrelated or problematic packages to speedup build (optional)
```sh
echo 'CONFIG_PACKAGE_kmod-ath=n' >> .config
#echo 'CONFIG_PACKAGE_kmod-ath3k=n' >> .config
echo 'CONFIG_PACKAGE_kmod-ath5k=n' >> .config
echo 'CONFIG_PACKAGE_kmod-ath9k=n' >> .config
echo 'CONFIG_PACKAGE_kmod-ath10k=n' >> .config
echo 'CONFIG_PACKAGE_kmod-ath10k-ct=n' >> .config
echo 'CONFIG_PACKAGE_kmod-ath11k=n' >> .config
echo 'CONFIG_PACKAGE_kmod-ath12k=n' >> .config
echo 'CONFIG_PACKAGE_kmod-batman-adv=n' >> .config
echo 'CONFIG_PACKAGE_kmod-dahdi=n'  >> .config
echo 'CONFIG_PACKAGE_r8152-firmware=n'  >> .config
echo 'CONFIG_PACKAGE_r8169-firmware=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8101=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8125=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8125-rss=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8126=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8126-rss=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8127=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8127-rss=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8168=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-r8168-rss=n'  >> .config
echo 'CONFIG_PACKAGE_kmod-rtw88=n'  >> .config
```


### Should NOT be removed
followings are included in release builds directly or indirectly, removing it would change openwrt `vermagic`.

```
CONFIG_PACKAGE_kmod-b43             # depends CONFIG_HW_RANDOM
CONFIG_PACKAGE_kmod-b44             # includes CONFIG_B44
CONFIG_PACKAGE_kmod-r8169
```

### Build w/o `imagebuilder` package
If `CONFIG_BUILDBOT` is not defined then it'll remove kernel modules feed from firmware,
so we hack it that modules feed would be included anyway but omit generating sdk/imgbuilder pkgs. 
```sh
sed -i -E '/^[[:blank:]]*\$\(if \$\(CONFIG_BUILDBOT\), \\$/d'  include/feeds.mk
sed -i -E "s/(LINUX_VERMAGIC\).*';)\) \\\\/\1 \\\\/" include/feeds.mk
sed -i 's/CONFIG_BUILDBOT=y//g' .config
```


run `make defconfig && make V=s target/linux/compile` and `Ctrl-C` after `.vermagic` shows up
check kernel vermagic before continuing with image build - it should match if you are to use kmods from official repos!

```sh
cat build_dir/target-*/linux-*/linux-*/.vermagic
curl -s https://downloads.openwrt.org/releases/${owrtver}/targets/${owrttgt}/profiles.json | jq -r '.linux_kernel.vermagic'
```


Build toolchain and kernel first (optional)
```sh
ionice -c 3 nice -n15 make -j$(nproc) toolchain/compile
ionice -c 3 nice -n15 make -j$(nproc) target/linux/compile
```

Build firmware images
```sh
make defconfig && ionice -c 3 nice -n15 make -j$(nproc)
```

### Build ImageBuilder
for builds with image builder, omit side packages,
it will produce light imagebuilder that will fetch needed packages from repos if needed.
```sh
echo 'CONFIG_IB_STANDALONE=n'  >> .config
make defconfig && ionice -c 3 nice -n15 make -j$(nproc) target/imagebuilder/compile
```


## Related Issues

[mt7620 crash since kernel > 6.6.45](https://github.com/openwrt/openwrt/issues/16396)

[mt7620: workaround jal imm26 and redundant PAGE_ALIGN](https://github.com/openwrt/openwrt/pull/20553)

