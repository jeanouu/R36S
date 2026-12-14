## Exploring a fake R36S Batocera Clone

> **Scope:** This repo is a short analyze of an unusual R36S clone console I get from Aliexpress. It looks like some Gaminja Clone, but it's not exactly the same (A33 chip, slightly different motherboard...).

##  DISCLAIMER
This research documents the device's filesystem structure, partition layout, boot chain, operation system, and configuration management, conducted on personally owned hardware for interoperability and right-to-repair purposes. I'm not responsible of your usage of the information presented below.

## Legal Framework

This research is conducted under:

- **EU Directive 2009/24/EC** — Permits decompilation and analysis for interoperability purposes
- **DMCA § 1201(f)** — Interoperability exception for reverse engineering
- **Right to Repair** — Device owners' right to diagnose, maintain, and configure their own equipment

All copyrighted firmware images, proprietary binaries, and third-party tools have been removed from this repository. Only original research scripts, architectural documentation, and analysis reports are presented.

---

## WHAT IT LOOKS LIKE:
- Seller description announces : 64Gb sdcard (lasered on the card), RK3326S CPU (RK3326 lasered on the cpu), Mali-G31 GPU, 1Gb DDR4...
- When booting, it displays a nice R36S picture
- It displays a text animation at booting and shutdown :
Arkos 2.0 (07312025)
- In Emustation, it displays :
Distro Version: ArkOS 2.0 (07312025)
EMULATIONSTATION V2.13.0.0 CHMOD BUILD 20260928113258...
- 3500mAh battery

## WHAT IT REALLY IS:
Real hardware :
- unknown V1.2-2511 motherboard, not referenced anywhere on R36S wiki's.
- 16Gb sdcard
- Allwinner A23 CPU
- 1 chip of ram only : probably 512Mb or 256Mb, I can't say : laser inscriptions are clearly fake on this device...
- 3000mAh battery
- The real system is not ArkOS but Batocera, and it works perfectly.
- The sdcard itself seems unreadable under Linux/Windows. On the first sight, it seems impossible to add new roms or replace the running system.

## MAKE A BACKUP !!!

First of all, you must backup the working system as soon as you get the device.
Let's assume the card is on /dev/sdc (check with lsblk)

`sudo dd if=/dev/sdc of=~/r36s_fakeclone_orig.img bs=4M status=progress conv=noerror,sync`

## FEL mode / sunxi-tools

To enter the FEL mode, remove the sdcard and plug the usb otg port. Then:
dmesg

It will show something like :

Bus 003 Device 003: ID 1f3a:efe8 Allwinner Technology sunxi SoC OTG connector in FEL/flashing mode

`sudo apt install sunxi-tools`
`sudo sunxi-fel version`

AWUSBFEX soc=00001650(A23) 00000001 ver=0001 44 08 scratchpad=00007e00 00000000 00000000

`sudo sunxi-fel spiflash-info`

SPI support not implemented yet for 1650 (A23)!
No eMMC. Everything is on the sdcard.

I've to continue exploring with this tool.

## WHAT DID NOT WORK :
I tried to replace the system by the usual R36S / R36S Clone images found on the web (ArkOS, ArkOS4clone, DarkOS, DarkOS4Clone...) and various system specifically made for A23/A33 cpu (like GoodLuckOS, TreeFrogUI ...). None of them works on this device, yet. The device doesn't boot at all, or the screen lights and that's all. I tried to keep the booloader and just replace the system, but nothing worked, yet.

That's why you must have a safe copy of the original system shipped on the sdcard.

The original sdcard will die, and you'll be happy to be able to put back the original system on a new sdcard : there is no other image compatible with this device available on the Internet, yet.

## ANALYZE OF THE CARD
The sdcard is unreadable on Linux/Windows, but the system works perfectly, so the data is there and very ok.

`lsblk /dev/sdc`

NAME MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sdc    8:32   1 14,8G  0 disk 

```
sudo blkid /dev/sdc*
ls /dev/sdc*
sudo file -s /dev/sdc

```
No partiton detected, just "data".

##  FIXING PARTITION ATTEMPTS
Download [TestDisk](https://www.cgsecurity.org/wiki/TestDisk_Download) and try to analyse the sdcard.

In MBR mode : it founds a FAT32 at the end of the sdcard. It can be fixed, and then readable from your OS. The roms live there. Its size can be increase to the max of the sdcard. The system remain functionnal. It's great. You'll be able to add/remove games roms.

In GPT mode : if founds more partitions, but if after fixing them, the system won't boot. The GPT table overwritte the sunxi mbr table, that is used to boot. I tried to reduce GPT table size, rewrite the broken part of the bootloader, but it didn't work too. Anyway, there are the partitions found this way :

```
Zone	Start (octets)	End (octets) 
VOLUMN (FAT)	21495808	155713536	FAT
952Mo RAW	155713536	1108082688	RAW
BATOCERA (FAT)	1108082688	1242300416	FAT
SHARE (ext4, 1 Gio)	1242300416	2316042240	EXT4
ROMS (FAT32, 13 Go)	2316042240	end	FAT32
```

Analyzing the strings in the image, I found few interesting stuff. It's using ANDROID! / U-boot bootloader and ARM OpenWrt Linux-3.4.39 kernel.

And there is the sunxi mbr partition table :

`xxd -s 20971520 -l 1024 r36s_fakeclone_orig.img`
```
01400000: 53e7 384a 0002 0000 736f 6674 7734 3131  S.8J....softw411
01400010: 0400 0000 0000 0000 0700 0000 0000 0000  ................
01400020: 0000 0000 0004 0000 0000 0000 0020 0000  ............. ..
01400030: 4449 534b 0000 0000 0000 0000 0000 0000  DISK............
01400040: 626f 6f74 2d72 6573 0000 0000 0000 0000  boot-res........
01400050: 0080 0000 0000 0000 0000 0000 0000 0000  ................
01400060: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400070: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400080: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400090: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014000a0: 0000 0000 0024 0000 0000 0000 0002 0000  .....$..........
014000b0: 4449 534b 0000 0000 0000 0000 0000 0000  DISK............
014000c0: 656e 7600 0000 0000 0000 0000 0000 0000  env.............
014000d0: 0080 0000 0000 0000 0000 0000 0000 0000  ................
014000e0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014000f0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400100: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400110: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400120: 0000 0000 0026 0000 0000 0000 0040 0000  .....&.......@..
01400130: 4449 534b 0000 0000 0000 0000 0000 0000  DISK............
01400140: 626f 6f74 0000 0000 0000 0000 0000 0000  boot............
01400150: 0080 0000 0000 0000 0000 0000 0080 0000  ................
01400160: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400170: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400180: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400190: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014001a0: 0000 0000 0066 0000 0000 0000 0000 2000  .....f........ .
014001b0: 4449 534b 0000 0000 0000 0000 0000 0000  DISK............
014001c0: 656d 7573 7973 7465 6d00 0000 0000 0000  emusystem.......
014001d0: 0080 0000 0000 0000 0000 0000 0000 0000  ................
014001e0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014001f0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400200: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400210: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400220: 0000 0000 0066 2000 0000 0000 0000 0400  .....f .........
01400230: 4449 534b 0000 0000 0000 0000 0000 0000  DISK............
01400240: 726f 6f74 6673 0000 0000 0000 0000 0000  rootfs..........
01400250: 0080 0000 0000 0000 0000 0000 0000 0000  ................
01400260: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400270: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400280: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400290: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014002a0: 0000 0000 0066 2400 0000 0000 0000 2000  .....f$....... .
014002b0: 4449 534b 0000 0000 0000 0000 0000 0000  DISK............
014002c0: 726f 6f74 6673 5f64 6174 6100 0000 0000  rootfs_data.....
014002d0: 0080 0000 0000 0000 0000 0000 0000 0000  ................
014002e0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014002f0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400300: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400310: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400320: 0000 0000 0066 4400 0000 0000 0000 0000  .....fD.........
01400330: 4449 534b 0000 0000 0000 0000 0000 0000  DISK............
01400340: 5544 4953 4b00 0000 0000 0000 0000 0000  UDISK...........
01400350: 0081 0000 0000 0000 0000 0000 0000 0000  ................
01400360: 0080 0000 0000 0000 0000 0000 0000 0000  ................
01400370: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400380: 0000 0000 0000 0000 0000 0000 0000 0000  ................
01400390: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014003a0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014003b0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014003c0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014003d0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014003e0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
014003f0: 0000 0000 0000 0000 0000 0000 0000 0000  ................
```

The OS is a batocera linux embbed in squashfs, we can make an image and explore it. We could even modify it, rebuild it, change it completely, and re-flash it... I didn't tried yet. Just keep in mind the sizes and positions here are corresponding to my system image, and will probably not work on other system images.

`dd if=r36s_fakeclone_orig.img of=rootfs.sqfs bs=512 skip=67072 count=1958240 status=progress`

`unsquashfs -s rootfs.sqfs`
```
Creation or last append time Mon Sep 28 05:34:32 2026
Filesystem size 1002618628 bytes (979119.75 Kbytes / 956.17 Mbytes)
Compression zstd
Block size 131072
Filesystem is exportable via NFS
Inodes are compressed
Data is compressed
Uids/Gids (Id table) are compressed
Fragments are compressed
Always-use-fragments option is not specified
Xattrs are compressed
Duplicates are removed
Number of fragments 2355
Number of inodes 55653
Number of ids 3
Number of xattr ids 0
```

`unsquashfs -d rootfs_out rootfs.sqfs`

There is another little squashfs containing the fake ArkOS boot animation :

`dd if=r36s_fakeclone_orig.img of=small.sqfs bs=1 skip=1110170112 count=4629 status=progress`

`unsquashfs -s small.sqfs`
```
Found a valid SQUASHFS 4:0 superblock on small.sqfs.
Creation or last append time Mon Sep 28 05:34:34 2026
Filesystem size 4629 bytes (4.52 Kbytes / 0.00 Mbytes)
Compression zstd
Block size 131072
Filesystem is exportable via NFS
Inodes are compressed
Data is compressed
Uids/Gids (Id table) are compressed
Fragments are compressed
Always-use-fragments option is not specified
Xattrs are compressed
Duplicates are removed
Number of fragments 1
Number of inodes 6
Number of ids 1
Number of xattr ids 0
unsquashfs -d small_out small.sqfs
```

The SHARE ext4 volum can be mount on Linux. It contains Batocera userdata. Unlike the system that is a readonly squashfs, this volumn can be mount in rw and then modified. You may need to check and repair the filesystem. Be sure the volum is not mount before.

`sudo losetup -o 1242300416 --sizelimit 1073741824 -f --show /dev/sdc`

Assuming it's loaded on /dev/loop0, you may need to check and repair it first :
```
sudo e2fsck -n /dev/loop0
sudo e2fsck -fy /dev/loop0

```
Then mount in read-and-write :
```
sudo mkdir -p /mnt/sw
sudo mount -o rw /dev/loop0 /mnt/sw
```
You can now analyze the config, update it, etc.
Then close the volume properly to keep the sdcard clean.

```
sync
sudo umount /mnt/sw
sudo losetup -d /dev/loop0
```


## EXTENDING THE ROM FAT32 PARTITION
It's usefull after burning the original image into a bigger sdcard, or to get the lost space of the end of the original 16Gb sdcard for me. Maybe it can be done simply from gparted GUI, but there is how I proceed :

Be sure to umount the partition first, and let's assume it's on /dev/sdc1.

Check the disk:

`sudo fsck.vfat -r /dev/sdc1`

Repair the errors:

`sudo fsck.vfat -n /dev/sdc1`

Increase size in partition table:

`sudo sfdisk --no-reread -N 1 /dev/sdc <<< "start=4524032, size=26605568, type=c"`

Increase the fat size to the max:

`sudo fatresize -s 13622050816 /dev/sdc1`

Unfortunately it didn't work for me, so I fixed this directly in gparted. It didn't break the boot, fine :)

## VARIOUS BATOCERA STUFF
I tried to activate od-commander, adding a .odc file in /roms/odcommander. The app appeared in emustation, but doesn't start (it displays a black screens and return to emu station). As long as there is no log, it's hard to debug...

## FEW SHORTCUTS
- To quit any game : press "select + start", few times.

- Gamegear / Megadrive / Gameboy / Gameboy Advance / Gameboy Color / Sega Master System / Neo Geo / Neo Geo Pocket Color / PC-Engine / Playstation / Sega 100 / NES / Super NES :

Press "SELECT + X" to access RetroArch config panel. It's named "ArkOS" on my device.
Press "B" to get more options. You can find lot of information about the system and the device itself.
Eg. RAM: 754/996MB. So the chip is really a 1GB one ? Sounds great !

- Nintendo DS

Press right joystick to acecss a config panel, very specific to this double screen console

- PSP

Press right joysticj to access PPSSPP config panel

- capcom I / capcom II / capcom III / Nintendo 64

I wasn't able to find any config panel.

## IDEAS / TODO / ROADMAP
- Checking the exact hardware specs, especially the RAM
- Investigating the swap. It looks like it's in a file actually. I would like to try Zram instead.
- Trying to make the Batocera ports working
- Testing other OS: [GoodluckOS](https://github.com/CodeZombie/goodluckOS) looks interesting but it doesn't run on my device actually
- Reproducing the initial Batocera config and built, to be able to update it in the squashfs
- Reproducing the booting chain, config and compilation
