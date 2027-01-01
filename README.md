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


>[!Warning]
> Two tables below is not perfectly correct, you might want to double check with your device's firmware.

# License

This repository is licensed under GNU General Public License version 3.0 (GNU GPLv3 for short). Please refer to [GNU website](https://www.gnu.org/licenses/gpl-3.0.html) or [this repository's license file](./LICENSE).

# The Firmware

Device has 14 partitions, unfortunately I cannot pull `mtdblock0` from device, either it has bad sectors or I have insufficient permission (`root` account, but not everything is accessible *I guess*).

| Partition | Block Size | Name | Binwalk output |
| :--- | :--- | :--- | :--- |
| `mtdblock0` | 00140000 | Boot1 | *Not available* |
| `mtdblock1` | 000c0000 | Boot2 | ```uImage header, header size: 64 bytes, header CRC: 0x7700E91E, created: 2019-11-04 10:20:05, image size: 76124 bytes, Data Address: 0x83C00000, Entry Point: 0x83C00000, data CRC: 0x40953419, OS: Firmware, CPU: MIPS, image type: Firmware Image, compression type: lzma, image name: "U-Boot 2011.12.NA-svn133431 for " ; uImage header, header size: 64 bytes, header CRC: 0x7700E91E, created: 2019-11-04 10:20:05, image size: 76124 bytes, Data Address: 0x83C00000, Entry Point: 0x83C00000, data CRC: 0x40953419, OS: Firmware, CPU: MIPS, image type: Firmware Image, compression type: lzma, image name: "U-Boot 2011.12.NA-svn133431 for "``` |
| `mtdblock2` | 00100000 | eepromm2 | **Blank* |
| `mtdblock3` | 00100000 | eepromm1 | **Blank* |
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
I have tried clock shorting method on SPI NAND, but it immediately returns to boot sequence after I pull the probe. I managed to get some commands here:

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
