Installer image size - 18944K

```log
## Boot mem map

Reading from volume 'kernel' to 0x46000000, size 0x0 ... OK
## Loading kernel from FIT Image at 46000000 ...
   Using 'config-1' configuration
   Trying 'kernel-1' kernel subimage
     Description:  ARM64 OpenWrt Linux-6.18.55
     Type:         Kernel Image
     Compression:  lzma compressed
     Data Start:   0x460000fc
     Data Size:    4680846 Bytes = 4.5 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: 0x48000000
     Entry Point:  0x48000000
     Hash algo:    crc32
     Hash value:   847832e1
     Hash algo:    sha1
     Hash value:   019a195a3eecf52aca7b36aec715192b2b253397
   Verifying Hash Integrity ... crc32+ sha1+ OK
## Loading ramdisk from FIT Image at 46000000 ...
   Using 'config-1' configuration
   Trying 'initrd-1' ramdisk subimage
     Description:  ARM64 OpenWrt elecom_wrc-x6000qs-ubi initrd
     Type:         RAMDisk Image
     Compression:  Unknown Compression
     Data Start:   0x46476ecc
     Data Size:    14601692 Bytes = 13.9 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: unavailable
     Entry Point:  unavailable
     Hash algo:    crc32
     Hash value:   3c34bbc3
     Hash algo:    sha1
     Hash value:   0570127298ab0b160c66dfcc9c216dec16a62af3
   Verifying Hash Integrity ... crc32+ sha1+ OK
WARNING: 'compression' nodes for ramdisks are deprecated, please fix your .its file!
## Loading fdt from FIT Image at 46000000 ...
   Using 'config-1' configuration
   Trying 'fdt-1' fdt subimage
     Description:  ARM64 OpenWrt elecom_wrc-x6000qs-ubi device tree blob
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x47263dbc
     Data Size:    23712 Bytes = 23.2 KiB
     Architecture: AArch64
     Load Address: 0x47000000
     Hash algo:    crc32
     Hash value:   6074ed99
     Hash algo:    sha1
     Hash value:   7453ebe07fc874ed07e714a6ffe63afad5aad243
   Verifying Hash Integrity ... crc32+ sha1+ OK
Error: fdt overwritten
Could not find a valid device tree
Hit any key to stop autoboot:  0
Unknown command 'baudrate=115200' - try 'help'
```




## RCA

```log
## Loading kernel from FIT Image at 46000000 ...
...
Load Address: 0x48000000
Entry Point:  0x48000000
...
## Loading ramdisk from FIT Image at 46000000 ...
...
Data Start:   0x46476ecc
Data Size:    14601692 Bytes = 13.9 MiB
...
## Loading fdt from FIT Image at 46000000 ...
...
Data Start:   0x47263dbc
Data Size:    23712 Bytes = 23.2 KiB
Load Address: 0x47000000
...
Error: fdt overwritten
Could not find a valid device tree
```

FIT layout:

| Component | Address | Size |
|---|---:|---:|
| FIT image | `0x46000000` | — |
| Kernel data | `0x460000fc` | 4,680,846 bytes |
| Initramfs data | `0x46476ecc` | 14,601,692 bytes |
| DTB data | `0x47263dbc` | 23,712 bytes |
| Kernel load address | `0x48000000` | — |
| DTB load address | `0x47000000` | — |


The problem is that U-Boot's FDT relocation destination (0x47000000) conflicts with memory occupied by another loaded component or its reserved region.

In particular, the initramfs is loaded from the FIT image at 0x46476ecc, and its data extends to approximately 0x47263dbc.

The DTB destination at 0x47000000 falls inside that region.

Consequently, U-Boot refuses to relocate the FDT.

Overlap ~2.5MiB

initrd-1    14259K
kernel-1    4680846




