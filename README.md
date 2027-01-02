# Overview

This repository is dedicated to CIG G-97RG6W GPON terminal.

>[!CAUTION]
>**DISCLAIMER:**
> - **I AM NOT RESPONSIBLE** to any damage caused by using any material in this repository.
>
> - This repository is for research and documentation only.
>
> - All information is provided "**AS IS**" without any warranty of accuracy, completeness or fitness for a particular purpose.
>
> - Make sure you legally own the device, not rental/loan or service agreements. Check the contract with your provider.
>
>I **DO NOT ENCOURAGE** unauthorized modification, circumvention of ISP restrictions or violation of contractual obligations.
>
>You can use [my firmware dump](../../releases) as the final choice if your device's firmware gone wrong, but first, **CREATE A BACKUP OF YOUR EEPROM1 AND EEPROM2** since it carries **ENVIRONMENT VARIABLES, MAC ADDRESS and DEVICE'S CREDENTIALS**
>
>**YOU ARE ON YOURSELF IF ANYTHING GOES OFF, I DO NOT HAVE ANY RESPONSIBILITY TO ASSIST YOU ON CLEANING YOUR MESS**


>[!Warning]
> Three tables below is not perfectly correct, you might want to double check with your device's firmware.

# License

This repository is licensed under GNU General Public License version 3.0 (GNU GPLv3 for short). Please refer to [GNU website](https://www.gnu.org/licenses/gpl-3.0.html) or [this repository's license file](./LICENSE).

# The Firmware

Device has 14 partitions, unfortunately I cannot pull `mtdblock0` from device, either it has bad sectors or I have insufficient permission (`root` account, but not everything is accessible *I guess*).

| Partition | Block Size | Name | Binwalk output |
| :--- | :--- | :--- | :--- |
| `mtdblock0` | 00140000 | Boot1 | *Not available* |
| `mtdblock1` | 000c0000 | Boot2 | ```uImage header, header size: 64 bytes, header CRC: 0x7700E91E, created: 2019-11-04 10:20:05, image size: 76124 bytes, Data Address: 0x83C00000, Entry Point: 0x83C00000, data CRC: 0x40953419, OS: Firmware, CPU: MIPS, image type: Firmware Image, compression type: lzma, image name: "U-Boot 2011.12.NA-svn133431 for " ; uImage header, header size: 64 bytes, header CRC: 0x7700E91E, created: 2019-11-04 10:20:05, image size: 76124 bytes, Data Address: 0x83C00000, Entry Point: 0x83C00000, data CRC: 0x40953419, OS: Firmware, CPU: MIPS, image type: Firmware Image, compression type: lzma, image name: "U-Boot 2011.12.NA-svn133431 for "``` |
| `mtdblock2` | 00100000 | eepromm2 | *Environment variables, MAC Address & credentials* |
| `mtdblock3` | 00100000 | eepromm1 | *Environment variables, MAC Address & credentials* |
| `mtdblock4` | 00200000 | Config1 | ```JFFS2 filesystem, big endian``` |
| `mtdblock5` | 00200000 | Config2 | ```JFFS2 filesystem, big endian``` |
| `mtdblock6` | 00500000 | KernelA | ```uImage header, header size: 64 bytes, header CRC: 0xC784EBDC, created: 2022-06-20 09:09:12, image size: 2835781 bytes, Data Address: 0x80000000, Entry Point: 0x80000000, data CRC: 0xEA7D722B, OS: Linux, CPU: MIPS, image type: OS Kernel Image, compression type: lzma, image name: "Linux Kernel Image  [rg6w065]" ; LZMA compressed data, properties: 0x5D, dictionary size: 16777216 bytes, uncompressed size: 10196864 bytes``` |
| `mtdblock7` | 01c00000 | ImageA | ```Squashfs filesystem, little endian, version 4.0, compression:xz, size: 16956282 bytes, 1205 inodes, blocksize: 131072 bytes, created: 2022-06-30 02:56:47 ; xz compressed data ; ESP Image (ESP32): segment count: 3, flash mode: QUIO, flash speed: 40MHz, flash size: 1MB, entry address: 0x102bb64, hash: none ``` |
| `mtdblock8` | 00500000 | KernelB | ```uImage header, header size: 64 bytes, header CRC: 0x3A286582, created: 2021-09-17 09:40:58, image size: 2828265 bytes, Data Address: 0x80000000, Entry Point: 0x80000000, data CRC: 0x6B00978A, OS: Linux, CPU: MIPS, image type: OS Kernel Image, compression type: lzma, image name: "Linux Kernel Image  [rg6w055a]" ; LZMA compressed data, properties: 0x5D, dictionary size: 16777216 bytes, uncompressed size: 10164096 bytes ; JBOOT STAG header, image id: 5, timestamp 0x87382297, image size: 858241621 bytes, image JBOOT checksum: 0x6FC3, header JBOOT checksum: 0xD456``` |
| `mtdblock9` | 01c00000 | ImageB | ```Squashfs filesystem, little endian, version 4.0, compression:xz, size: 16891450 bytes, 1189 inodes, blocksize: 131072 bytes, created: 2021-09-17 09:48:45 ; xz compressed data``` |
| `mtdblock10` | 01400000 | OsgiA | ```JFFS2 filesystem, big endian``` |
| `mtdblock11` | 01400000 | OsgiB | **Blank* |
| `mtdblock12` | 00500000 | linux | ```uImage header, header size: 64 bytes, header CRC: 0xC784EBDC, created: 2022-06-20 09:09:12, image size: 2835781 bytes, Data Address: 0x80000000, Entry Point: 0x80000000, data CRC: 0xEA7D722B, OS: Linux, CPU: MIPS, image type: OS Kernel Image, compression type: lzma, image name: "Linux Kernel Image  [rg6w065]" ; LZMA compressed data, properties: 0x5D, dictionary size: 16777216 bytes, uncompressed size: 10196864 bytes``` |
| `mtdblock13` | 01c00000 | rootfs | ```Squashfs filesystem, little endian, version 4.0, compression:xz, size: 16956282 bytes, 1205 inodes, blocksize: 131072 bytes, created: 2022-06-30 02:56:47 ; xz compressed data ; ESP Image (ESP32): segment count: 3, flash mode: QUIO, flash speed: 40MHz, flash size: 1MB, entry address: 0x102bb64, hash: none``` |

# U-boot
I have tried clock shorting method on SPI NAND, but it immediately returns to boot sequence after I pull the probe.

The device wants a specific hexdecimal bytes, which is `0x1B 0x1D 0x0F 0x0B` in order to get into u-boot.

| U-boot Command | Usage |
| :--- | :--- |
| `?` | Alias for 'help' |
| `base` | Print or set address offset |
| `bdinfo` | Print Board Info structure |
| `boot` | Boot default, i.e., run 'bootcmd' |
| `bootd` | Boot default, i.e., run 'bootcmd' |
| `bootm` | Boot application image from memory |
| `bootp` | Boot image via network using BOOTP/TFTP protocol
| `btg` | Bus traffic generator sub-system |
| `cmp` | Memory compare
| `coninfo` | Print console devices and information |
| `cp` | Memory copy |
| `crc32` | Checksum calculation |
| `echo` | Echo args to console |
| `editenv` | Edit environment variable |
| `eeprom` | EEPROM sub-system |
| `env` | Environment handling commands |
| `exit` | Exit script|
| `false` | Do nothing, unsuccessfully |
| `go` | Start application at address 'addr' |
| `help` | Print command description/usage | 
| `iminfo` | Print header information for application image |
| `imxtract` | Extract a part of a multi-image |
| `itest` | Return true/false on integer compare |
| `loadb` | Load binary file over serial line (kermit mode) |
| `loads` | Load S-Record file over serial line |
| `loady` | Load binary file over serial line (ymodem mode) |
| `loop` | Infinite loop on address range | 
| `md` | Memory display |
| `mdram_test` | Do DRAM test. |
| `mm` | Memory modify (auto-incrementing address) |
| `msnaf_test` | Do spi-nand flash test. |
| `mtest` | Simple RAM read/write test |
| `mw` | Memory write (fill) | 
| `nand_badblock` | Test/Set block health status |
| `nm` | Memory modify (constant address) |
| `printenv` | Print environment variables |
| `reset` | Perform RESET of the CPU |
| `reset_all` | Perform whole chip RESET of the CPU |
| `reset_sw` | Perform software RESET |
| `run` | Run commands in an environment variable |
| `saveenv` | Save environment variables to persistent storage |
| `setenv` | Set environment variables |
| `showvar` | Print local hushshell variables |
| `sleep` | Delay execution for some time |
| `source` | Run script from memory |
| `spi_nand` | SPI-NAND sub-system |
| `test` | Minimal test like /bin/sh |
| `tftpboot` | Boot image via network using TFTP protocol |
| `true` | Do nothing, successfully |
| `upgdimage` | Upgrade runtime image via network using TFTP protocol |
| `upimgtar` | Update kernel and rootfs by tar format on luna platform |
| `upvmimg` | Update kernel and rootfs by vmimg format on luna platform |
| `version` | Print monitor, compiler and linker version |

# U-boot env variables

>[!Important]
>These ENV variables is changed because I bricked it, you can use it as reference.

```
activeimage=imageb
adminen=1
b0=setenv bootargs ${bootargs_base} ${mtdparts0};spi_nand read ${freeAddr} ${fl}
b1=setenv bootargs ${bootargs_base} ${mtdparts1};spi_nand read ${freeAddr} ${fl}
baudrate=115200
boot_by_commit=if itest.s ${sw_commit} == 0;then run set_act0;run b0;else run si
boot_by_tryactive=if itest.s ${sw_tryactive} == 0;then setenv sw_tryactive 2;sei
bootargs= root=/dev/mtdblock9
bootargs_base=console=ttyS0,115200
bootcmd=mw b8000600 0;setenv bootargs console=ttyS0,115200 mtdparts=spinand:1280
bootdelay=3
bootfile=uImage
bootpth=flash
en_wdt=mw b8003268 e7c00000
erase_cfgfs=spi_nand erase ${fl_cfgfs} ${fl_cfgfs_sz}
erase_env=spi_nand erase ${fl_env} ${fl_env_sz} && spi_nand erase ${fl_env2} ${}
eth1addr=FF:FF:FF:FF:FF:FF
ethact=LUNA GMAC
ethaddr=FF:FF:FF:FF:FF:FF
fl_boot_sz=140000
fl_cfgfs=400000
fl_cfgfs_sz=200000
fl_env=200000
fl_env2=300000
fl_env_sz=100000
fl_kernel1=800000
fl_kernel1_sz=500000
fl_kernel2=2900000
fl_kernel2_sz=500000
fl_rootfs1=d00000
fl_rootfs1_sz=1c00000
fl_rootfs2=2e00000
fl_rootfs2_sz=1c00000
freeAddr=83000000
ftfp_base=83c40000
fx1000_init=mw bb000084 00000048
gatewayip=255.255.255.255
ipaddr=255.255.255.255
kernel_img=uImage
mtdparts0=mtdparts=spinand:1280K(Boot1),768K(Boot2),1M(eeprom2),1M(eeprom1),2M(7
mtdparts1=mtdparts=spinand:1280K(Boot1),768K(Boot2),1M(eeprom2),1M(eeprom1),2M(9
mupgrade_en=1
netmask=255.255.255.255
rd_upk=echo @@@@@ Warning!!! This is RD command! @@@@@; tftp ${ftfp_base} ${ker}
rd_upk1=echo @@@@@ Warning!!! This is RD command! @@@@@; tftp ${ftfp_base} ${ke}
rd_upr=echo @@@@@ Warning!!! This is RD command! @@@@@; tftp ${ftfp_base} ${roo}
rd_upr1=echo @@@@@ Warning!!! This is RD command! @@@@@; tftp ${ftfp_base} ${ro}
rootfs_img=squashfs.img.crc
serverip=255.255.255.255
set_act0=if itest.s ${sw_active} != 0;then setenv sw_active 0;saveenv;fi
set_act1=if itest.s ${sw_active} != 1;then setenv sw_active 1;saveenv;fi
sgmii_init=mw bb000084 00000044
stderr=serial
stdin=serial
stdout=serial
sw_active=0
sw_commit=0
sw_tryactive=2
sw_version0=0
sw_version1=0
uboot_img=encode_uboot.img
upb=tftp ${ftfp_base} ${uboot_img} && crc32 ${fileaddr} ${filesize} && spi_nand}
upgdstatus=1
upgdtest=1
upt=tftp 80000000 img.tar && upimgtar ${fileaddr} ${filesize}
upv=tftp 80000000 vm.img;upvmimg ${fileaddr}
yu=loady 80000000 && cp.b 80000000 81000000 ${filesize} && cmp.b 80000000 81000}
```

# Partition scheme

| Start address | End address | Partition Name |
| :--- | :--- | :--- |
| 0x000000000000 | 0x000000140000 | `Boot1` |
| 0x000000140000 | 0x000000200000 | `Boot2` |
| 0x000000200000 | 0x000000300000 | `eeprom2` |
| 0x000000300000 | 0x000000400000 | `eeprom1` |
| 0x000000400000 | 0x000000600000 | `Config1` |
| 0x000000600000 | 0x000000800000 | `Config2` |
| 0x000000800000 | 0x000000d00000 | `KernelA` |
| 0x000000d00000 | 0x000002900000 | `ImageA` |
| 0x000002900000 | 0x000002e00000 | `KernelB` |
| 0x000002e00000 | 0x000004a00000 | `ImageB` |
| 0x000004a00000 | 0x000005e00000 | `OsgiA` |
| 0x000005e00000 | 0x000007200000 | `OsgiB` |
| 0x000000800000 | 0x000000d00000 | `linux` |
| 0x000000d00000 | 0x000002900000 | `rootfs` |

# Hardware Specs

SoC: Realtek RTL9607C

WiFi chip: RTL8192ER and RTL8812BRH

SPI NAND Flash: Winbond W25N01GVZEIR 1Gbit (128MB)

DRAM: 256MB

Ethernet Isolation trasformer module: U&T UTG48T03

# Miscellaneous
CIG G-97RG6W is an OEM GPON terminal manufactured for ISP (Eg. FPT Telecom), its firmware is nowhere to be found when it comes to update, ISP might push their update via specific management protocol (Eg. TR-069).

On SPI NAND Flash, there is something called ECC (Error Correction Code), it is used to find and repair bad sectors on the chip. CH341A may not be able to read full OOB or keep metadata parameters.

Some ISPs allow user to access shell easily, most common method is via telnet, you can enable it in web management page, also telnet credentials can be modified.

SSH might not work, check the device yourself whether it allows password login or not. You may find it difficult to use telnet but trust me, SSH is not so good in these devices
