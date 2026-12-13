
Loading 31 MiB firmware image fails due to FTD conflict


```log
No size specified -> Using max size (31870976)
Read 31870976 bytes from volume fit to 0000000046000000

## Checking Image at 46000000 ...
   FIT image found
   FIT description: ARM64 OpenWrt FIT (Flattened Image Tree)
    Image 0 (kernel-1)
     Description:  ARM64 OpenWrt Linux-6.18.64
     Type:         Kernel Image
     Compression:  lzma compressed
     Data Start:   0x46001000
     Data Size:    4640806 Bytes = 4.4 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: 0x48000000
     Entry Point:  0x48000000
     Hash algo:    crc32
     Hash value:   e3e8713d
     Hash algo:    sha1
     Hash value:   dacbb137cc197fae95337f1f937b86fea43d0139
    Image 1 (fdt-1)
     Description:  ARM64 OpenWrt elecom_wrc-x6000qs-ubi device tree blob
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x4646f000
     Data Size:    23578 Bytes = 23 KiB
     Architecture: AArch64
     Load Address: 0x47000000
     Hash algo:    crc32
     Hash value:   a5752ac1
     Hash algo:    sha1
     Hash value:   6876ceb5199b294fd065c2de3e934742edfb78a2
    Image 2 (rootfs-1)
     Description:  ARM64 OpenWrt elecom_wrc-x6000qs-ubi rootfs
     Type:         Filesystem Image
     Compression:  uncompressed
     Data Start:   0x46475000
     Data Size:    27103232 Bytes = 25.8 MiB
     Hash algo:    crc32
     Hash value:   c96efab8
     Hash algo:    sha1
     Hash value:   cd137910e4933f1d2e8a995bcef3a43352e204a1
    Default Configuration: 'config-1'
    Configuration 0 (config-1)
     Description:  OpenWrt elecom_wrc-x6000qs-ubi
     Kernel:       kernel-1
     FDT:          fdt-1
     Loadables:    rootfs-1
## Checking hash(es) for FIT Image at 46000000 ...
   Hash(es) for Image 0 (kernel-1): crc32+ sha1+
   Hash(es) for Image 1 (fdt-1): crc32+ sha1+
   Hash(es) for Image 2 (rootfs-1): crc32+ sha1+
## Loading kernel (any) from FIT Image at 46000000 ...
   Using 'config-1' configuration
   Trying 'kernel-1' kernel subimage
     Description:  ARM64 OpenWrt Linux-6.18.64
     Type:         Kernel Image
     Compression:  lzma compressed
     Data Start:   0x46001000
     Data Size:    4640806 Bytes = 4.4 MiB
     Architecture: AArch64
     OS:           Linux
     Load Address: 0x48000000
     Entry Point:  0x48000000
     Hash algo:    crc32
     Hash value:   e3e8713d
     Hash algo:    sha1
     Hash value:   dacbb137cc197fae95337f1f937b86fea43d0139
   Verifying Hash Integrity ... crc32+ sha1+ OK
## Loading fdt (any) from FIT Image at 46000000 ...
   Using 'config-1' configuration
   Trying 'fdt-1' fdt subimage
     Description:  ARM64 OpenWrt elecom_wrc-x6000qs-ubi device tree blob
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x4646f000
     Data Size:    23578 Bytes = 23 KiB
     Architecture: AArch64
     Load Address: 0x47000000
     Hash algo:    crc32
     Hash value:   a5752ac1
     Hash algo:    sha1
     Hash value:   6876ceb5199b294fd065c2de3e934742edfb78a2
   Verifying Hash Integrity ... crc32+ sha1+ OK
   Loading fdt from 0x4646f000 to 0x47000000
   Booting using the fdt blob at 0x47000000
Working FDT set to 47000000
## Loading loadables (any) from FIT Image at 46000000 ...
   Trying 'rootfs-1' loadables subimage
     Description:  ARM64 OpenWrt elecom_wrc-x6000qs-ubi rootfs
     Type:         Filesystem Image
     Compression:  uncompressed
     Data Start:   0x46475000
     Data Size:    27103232 Bytes = 25.8 MiB
     Hash algo:    crc32
     Hash value:   c96efab8
     Hash algo:    sha1
     Hash value:   cd137910e4933f1d2e8a995bcef3a43352e204a1
   Verifying Hash Integrity ... crc32 error!
Bad hash value for 'hash-1' hash node in 'rootfs-1' image node
Bad Data Hash
Loadable(s) is corrupt or invalid
```




```
| Component | Start address | End address |
|---|---:|---:|
| FIT image | `0x46000000` | `0x47E65000` |
| Kernel data | `0x46001000` | `0x4646E026` |
| FDT data (source) | `0x4646F000` | `0x46474C1A` |
| Rootfs data | `0x46475000` | `0x47E4E000` |
| FDT destination | `0x47000000` | `0x47005C1A` |
| Kernel destination | `0x48000000` | — |

```