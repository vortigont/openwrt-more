# Resizing mtd layout - ELECOM WRC-X1800GS

OpenWrt pull request [25478](https://github.com/openwrt/openwrt/pull/25478) (pending)



## Release builds

While PR is pending to upstream OpenWrt I can build release images with backported mtd layout patches.
Image builds rel [v25.12.6](https://github.com/vortigont/openwrt/releases/tag/rel_elecom_wrc-x1800gs_ubi_v25.12.6)


### Step-by-step build v25.12.6

```sh
export owrtver="25.12.6"
export owrttgt="ramips/mt7621"
export owrdevice="elecom_wrc-x1800gs"

# clone patched release branch
clone --depth 1 --branch elecom_wrc-x1800gs_ubi_v${owrtver} https://github.com/vortigont/openwrt.git

# fetch base config
wget -O .config https://downloads.openwrt.org/releases/${owrtver}/targets/${owrttgt}/config.buildinfo
# update/install feeds
./scripts/feeds update -a && ./scripts/feeds install -a
```

Configure our build. To reduce build time exclude additional components.
The only thing important is to make sure kernel vermagic matches official release so that resulting firmare would be able to install all kernel modules from the official repository.

```sh
echo 'CONFIG_TARGET_ramips_mt7620_DEVICE_${owrdevice}=y' >> .config
sed -i 's/CONFIG_TARGET_MULTI_PROFILE=y/CONFIG_TARGET_MULTI_PROFILE=n/g' .config
echo 'CONFIG_COLLECT_KERNEL_DEBUG=n'  >> .config
sed -i 's/CONFIG_ALL_NONSHARED=y/CONFIG_ALL_NONSHARED=n/g' .config
sed -i 's/CONFIG_SDK=y/CONFIG_SDK=n/g' .config
sed -i 's/CONFIG_SDK_LLVM_BPF=y/CONFIG_SDK_LLVM_BPF=n/g' .config
sed -i 's/CONFIG_IB=y/CONFIG_IB=n/g' .config
sed -i 's/CONFIG_MAKE_TOOLCHAIN=y/CONFIG_MAKE_TOOLCHAIN=n/g' .config
sed -i 's/CONFIG_NEED_BPF_TOOLCHAIN=y/CONFIG_NEED_BPF_TOOLCHAIN=n/g' .config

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


Build the images
```sh
ionice -c 3 nice -n15 make -j$(nproc)
```

check kernel vermagic matches official build

```sh
cat build_dir/target-*/linux-*/linux-*/.vermagic
curl -s https://downloads.openwrt.org/releases/${owrtver}/targets/${owrttgt}/profiles.json | jq -r '.linux_kernel.vermagic'
```
