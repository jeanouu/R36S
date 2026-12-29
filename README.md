## Exploring a fake R36S Batocera Clone

> **Scope:** This repo is a short analyze of an unusual R36S clone console I get from Aliexpress. It looks like some Gaminja Clone, but it's not exactly the same (A23 chip insted of A33, slightly different motherboard...). It's still a work in progress.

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
Real hardware (main device) :
- unknown V1.2-2511 motherboard, not referenced anywhere on R36S wiki's.
- 16Gb sdcard
- Allwinner A23 CPU
- 1 chip of ram only : probably 512Mb or 256Mb, I can't say : laser inscriptions are clearly fake on this device...
- 3000mAh battery
- The real system is not ArkOS but Batocera, and it works perfectly.
- The sdcard itself seems unreadable under Linux/Windows. On the first sight, it seems impossible to add new roms or replace the running system.

Main explored device (below) has a V1.2-2511 motherbard with 1 memory chip. Later I figured out that my secondary device has a RD36_V1.2 motherboard with 2 memory chips. They are very similar (same OS, same .fex files...). I'll note the differences I found.

## MAKE A BACKUP !!!

First of all, you must backup the working system as soon as you get the device.
Let's assume the card is on /dev/sdc (check with lsblk)

`sudo dd if=/dev/sdc of=~/r36s_fakeclone_orig.img bs=4M status=progress conv=noerror,sync`

I burned a new 64gb sdcard with this image.

## FEL mode / sunxi-tools

To enter the FEL mode, remove the sdcard and plug the usb otg port. Then:

`dmesg`

It will show something like :

Bus 003 Device 003: ID 1f3a:efe8 Allwinner Technology sunxi SoC OTG connector in FEL/flashing mode

`sudo apt install sunxi-tools`

`sudo sunxi-fel version`

AWUSBFEX soc=00001650(A23) 00000001 ver=0001 44 08 scratchpad=00007e00 00000000 00000000

`sudo sunxi-fel spiflash-info`

SPI support not implemented yet for 1650 (A23)!
No eMMC. Everything is on the sdcard.

I was able to use the FEL mode with the V1.2-2511 only, not with the RD36_V1.2.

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

The SHARE ext4 volum can be mounted in read-and-write (unlike the system that is a readonly squashfs). You may need to check and repair the filesystem first. Be sure the volum is not mounted before.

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

Volumn and Batocera boot partitons can be accessed/closed the same way.
```
sudo losetup -o 21495808 --sizelimit 134217728 -f --show /dev/sdc
sudo mount -o rw /dev/loop1 /mnt/volumn

sudo losetup -o 1108082688 --sizelimit 134217728 -f --show /dev/sdc
sudo mount -o rw /dev/loop2 /mnt/batocera

sync
sudo umount /mnt/volumn
sudo losetup -d /dev/loop1
sudo umount /mnt/batocera
sudo losetup -d /dev/loop2

```

I tried to activate od-commander, adding a .odc file in /roms/odcommander. The app appeared in emustation, but doesn't start (it displays a black screens and return to emu station). As long as there is no log, it's hard to debug...

## WIFI NETWORK
I've bien able to connect the device to my wifi network. It may be done directly from Emulation Station frontend, but editing batocera.conf is simpler once you have access to the file in the SAHRE ext4 partition. You may need to reboot twice, the configuration seems pushed in the batocera-boot.conf too.
```
wifi.enabled=1
wifi.ssid=XXXX
wifi.key=XXXX
```
I plugged a TP-Link Archer T3U-plus wifi key, to the USB OTG port, with a USB A to C adapter. Emulation Station displays "Wifi: Off" but the device is connected and can be pinged.

I just noted some problems with my 2 USB A to C adapter: one is working on the v1.2-2511, one is working on the RD36_V1.2 (needed the charging port to be plugged, unsure)...

My wifi key needs to have the powersave off in order to work correctly.

I created this executable strict `/userdata/system/services/wifipowersave` and activated it in `/userdata/system/batocera.conf`, line `system.services=wifipowersave` :

```
#!/bin/bash
start() {
    iw dev wlan0 set power_save off
}

stop() {
    iw dev wlan0 set power_save on
}

restart() {
    stop
    start
}

case "$1" in
    start)
        start
        ;;
    stop)
        stop
        ;;
    restart)
        restart
        ;;
    *)
        echo "Usage: $0 {start|stop|restart}"
        ;;
esac

exit $?
```

## SSH

- SSH: It looks like ssh server can be enabled from batocera.conf with `system.ssh.enabled=1`, but the binary is missing from the squashfs, so the server doesn't start.

- Netcat: nc binary is present. To start it : 1) create a executable start script file `/userdata/system/service/nc`  2) load the service in batocera.conf with  `system.services=nc`. I tried few commands line to start this Netcat server and nmap shows the open port, but when I try to connect on it, the connection closes immediately and remains closed. So the service start (at least to open the port), then die, and I was not able to use it.

- Dropbear: I downloaded a Dropbear package from [Arch](https://archlinuxarm.org/packages/armv7h/dropbear), extracted the binary and put it in `/userdata/system/bin/`.

All needed libraries where already in the squashfs: 
```
objdump -p dropbear-2026.95-1-armv7h.pkg/usr/bin/dropbear | grep NEEDED
  NEEDED               libz.so.1
  NEEDED               libcrypt.so.2
  NEEDED               libgcc_s.so.1
  NEEDED               libc.so.6
  NEEDED               ld-linux-armhf.so.3
```

Add ssh key in `/userdata/system/.ssh/authorized_keys`

Create a simple executable script `/userdata/system/service/dropbear` :

```
#!/bin/bash

start() {
    /userdata/system/bin/dropbear -R -D /userdata/system/.ssh -E >/userdata/system/logs/dropbear.log 2>&1
}

stop() {
    killall dropbear
}

restart() {
    stop
    start
}

case "$1" in
    start)
        start
        ;;
    stop)
        stop
        ;;
    restart)
        restart
        ;;
    *)
        echo "Usage: $0 {start|stop|restart}"
        ;;
esac


exit $?
```

Log files might help if the system doesn't start correctly (eg. missing dependancies with a Debian Dropbear binary). Remove the option to spare the sdcard if not needed.

Enable this new service in `/userdata/system/batocera.conf`, and reboot.
You may want to enable the zramswap script that is in the squashfs too ( `/usr/share/batocera/services/` ).

```
system.services=zramswap dropbear
```

Then you should be able to connect to device via ssh.
```
ssh -i ~/.ssh/your_key root@192.168.1.XXX
```
As far as I understand Batocera documentation, Dropbear should appear as a new service that can be enabled/disabled from Emulation Station, but not on my device, where most stuff related to the system parameters have been removed or hidden.

The ssh connexion will be lost when the console goes in suspend mode, but you can connect back when it wakes up (you may need to open back the Emulation Station panel to really wake it up).

It's possible to start Dropbear from the `/boot/boot-custom.sh`  or `/boot/postshare.sh`  too, in the [Batocera boot partition](https://wiki.batocera.org/launch_a_script).

## BATOCERA BOOT PARTITION

Few things to edit in the batocera boot, in batocera-boot.conf:

- to replace the swap file by zram:

```
swap.enabled=1
swap.zram.enabled=1
swap.file.enabled=0
```

- to disable the fake ArkOS boot animation, and put back the nice Batocera default splash screen :

```
bootanimation.enabled=0
bootanimation.shutdown=0
```

## MORE HARDWARE INFOS

Once you have the shell, it's easy to get more info about the hardware. 

```
cat /proc/version
Linux version 3.4.39 (nas@ubuntu-builder) (gcc version 6.4.1 (OpenWrt/Linaro GCC 6.4-2017.11 2017-11) ) #50 SMP PREEMPT Fri Sep 18 14:43:00 UTC 2026

cat /proc/cmdline
boot_type=1 disp_para=100 fb_base=0x46400000 cfg_base=0x0 cfg_size=0x0 config_size=38912 boot.serialno=000000000000ffffc000 console=ttyS2,115200 root=/dev/mmcblk0p5 rootwait init=/sbin/init rdinit=/init ion_cma_list=8m,32m,64m,128m,256m loglevel=4 partitions=boot-res@mmcblk0p1:env@mmcblk0p2:boot@mmcblk0p3:emusystem@mmcblk0p4:rootfs@mmcblk0p5:rootfs_data@mmcblk0p6:UDISK@mmcblk0p7 emusystem=/dev/mmcblk0p4 userdata=/dev/mmcblk0p6 gpt=1 fsck=/dev/mmcblk0p5,/dev/mmcblk0p6 systemd.unified_cgroup_hierarchy=0 systemd.debug_shell=ttyS2

cat /proc/cpuinfo
Processor	: ARMv7 Processor rev 5 (v7l)
processor	: 0
BogoMIPS	: 5714.28
processor	: 1
BogoMIPS	: 5714.28
Features	: swp half thumb fastmult vfp edsp thumbee neon vfpv3 tls vfpv4 idiva idivt 
CPU implementer	: 0x41
CPU architecture: 7
CPU variant	: 0x0
CPU part	: 0xc07
CPU revision	: 5
Hardware	: sun8i
Revision	: 0000
Serial		: 0c4930303053e2690b07
Chipid		: 00000000000000000000000000000000

cat /etc/fstab
proc		/proc	       proc     defaults	  0	 0
devpts		/dev/pts       devpts   defaults,gid=5,mode=620	  0	 0
tmpfs           /dev/shm       tmpfs    mode=0777         0      0
tmpfs           /tmp           tmpfs    mode=1777         0      0
tmpfs           /var           tmpfs    mode=1777         0      0
tmpfs           /run           tmpfs    mode=1777         0      0
tmpfs           /media         tmpfs    mode=1777         0      0 # to have it rw on xu4
sysfs		/sys	       sysfs    defaults	  0	 0

lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL,ROTA
NAME         SIZE TYPE FSTYPE   MOUNTPOINT        MODEL ROTA
loop0          8K loop squashfs /overlay/vendor            1
mmcblk0     59,5G disk                                     0
├─mmcblk0p1    4M part vfat     /media/Volumn              0
├─mmcblk0p2  256K part                                     0
├─mmcblk0p3    8M part vfat     /media/NO_LABEL            0
├─mmcblk0p4    1G part squashfs /overlay/base              0
├─mmcblk0p5  128M part vfat     /media/BATOCERA            0
├─mmcblk0p6    1G part ext4     /media/SHARE               0
└─mmcblk0p7 12,4G part vfat     /media/NO_LABEL_1          0
zram0        128M disk          [SWAP]                     0

lsblk
NAME        MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
loop0         7:0    0    8K  1 loop /overlay/vendor
mmcblk0     179:0    0 59,5G  0 disk 
├─mmcblk0p1 179:1    0    4M  0 part /media/Volumn
│                                    /boot-res
├─mmcblk0p2 179:2    0  256K  0 part 
├─mmcblk0p3 179:3    0    8M  0 part /media/NO_LABEL
├─mmcblk0p4 179:4    0    1G  0 part /overlay/base
├─mmcblk0p5 179:5    0  128M  0 part /media/BATOCERA
│                                    /boot
├─mmcblk0p6 179:6    0    1G  0 part /usr/share/emulationstation/themes
│                                    /media/SHARE
│                                    /userdata
└─mmcblk0p7 179:7    0 12,4G  0 part /media/NO_LABEL_1
                                     /userdata/themes
                                     /var/batocera_subdir_264123b912
                                     /userdata/screenshots
                                     /var/batocera_subdir_fe39e5a02e
                                     /userdata/roms
                                     /var/batocera_subdir_24d46ae9ca
zram0       254:0    0  128M  0 disk [SWAP]

batocera-version
42u-dev-7ca222bbc5 2026/09/24 21:49

batocera-info
Display Resolution: 640x480
Display Refresh Rate: 60Hz
Data Partition Format: ext4
Data Partition Available Space: 510M
Network IP Address: 192.168.1.53
Battery: 62%

cat /proc/meminfo
MemTotal:         524288 kB
MemFree:          182396 kB
Buffers:           50224 kB
Cached:           107300 kB
SwapCached:            0 kB
Active:           153060 kB
Inactive:         121892 kB
Active(anon):     117648 kB
Inactive(anon):      248 kB
Active(file):      35412 kB
Inactive(file):   121644 kB
Unevictable:          68 kB
Mlocked:              68 kB
HighTotal:             0 kB
HighFree:              0 kB
LowTotal:         511412 kB
LowFree:          182396 kB
SwapTotal:        131068 kB
SwapFree:         131068 kB
Dirty:                20 kB
Writeback:             0 kB
AnonPages:        117480 kB
Mapped:            19712 kB
Shmem:               472 kB
Slab:              16748 kB
SReclaimable:       8784 kB
SUnreclaim:         7964 kB
KernelStack:         712 kB
PageTables:         1024 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:      386772 kB
Committed_AS:     205588 kB
VmallocTotal:     499712 kB
VmallocUsed:        5176 kB
VmallocChunk:     247636 kB

cat /proc/swaps
Filename				Type		Size	Used	Priority
/dev/zram0                              partition	131068	0	100

for f in /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq; do echo "$f: $(cat "$f")"; done
/sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq: 1200000
/sys/devices/system/cpu/cpu1/cpufreq/scaling_cur_freq: 1200000

for z in /sys/class/thermal/thermal_zone*; do echo "$z $(cat "$z/type" 2>/dev/null) $(cat "$z/temp" 2>/dev/null)"; done
/sys/class/thermal/thermal_zone0 sunxi-therm 50

for p in /sys/class/power_supply/*; do echo "$p $(cat "$p/type" 2>/dev/null) $(cat "$p/capacity" 2>/dev/null)"; done
/sys/class/power_supply/ac Mains 
/sys/class/power_supply/battery Battery 62
/sys/class/power_supply/usb USB 

lsusb -t
/:  Bus 001.Port 001: Dev 001, Class=root_hub, Driver=sunxi-ehci/1p, 480M
/:  Bus 002.Port 001: Dev 001, Class=root_hub, Driver=sunxi-ohci/1p, 12M
/:  Bus 003.Port 001: Dev 001, Class=root_hub, Driver=sunxi_hcd_host0/1p, 12M
    |__ Port 001: Dev 002, If 0, Class=Hub, Driver=hub/5p, 480M
        |__ Port 001: Dev 003, If 0, Class=Vendor Specific Class, Driver=rtl88x2bu, 480M

```

top / vmstat show cpu usage around 40% on the 2 cores.

## FEW SHORTCUTS
- To quit any game : press "select + start", few times.

- Gamegear / Megadrive / Gameboy / Gameboy Advance / Gameboy Color / Sega Master System / Neo Geo / Neo Geo Pocket Color / PC-Engine / Playstation / Sega 100 / NES / Super NES :

Press "SELECT + X" to access RetroArch config panel. It's named "ArkOS" on my device.
Press "B" to get more options. You can find lot of information about the system and the device itself.
Eg. RAM: 754/996MB... Fake!

- Nintendo DS

Press right joystick to acecss a config panel, very specific to this double screen console

- PSP

Press right joysticj to access PPSSPP config panel

- capcom I / capcom II / capcom III / Nintendo 64

I wasn't able to find any config panel.

## EXTENDING THE ROM FAT32 PARTITION - NOT WORKING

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

Unfortunately it didn't work for me, so I fixed this directly in gparted.

But dmesg started to show errors (`Directory bread(block 26321511) failed`) when adding files up to the end of the partition. I tried to increase the partition and filesystem sizes to the max of the card (64gb) but lsblk still shows the end of the partition at ~16Gb, proof that the resize is to correctly applied. It may be related to the sunxi partition table, or it's something in the squashfs. I wasn't able to fix that yet.

`autoresize=true` in batocera-boot.conf doesn't work too, there is no `parted` in the squashfs.


## TRYING TO USE THE LAST PART OF THE SDCARD

I replaced the 16gb original sdcard by a 64gb, so there is a 43gb space after the 16gb image.

I tried to create fat32 / ext4 partitions from gparted on my computer, but it broke the boot.

So I made a partition of the last 43gb directly from the R36S this way:

```
fdisk -l /dev/mmcblk0
Disque /dev/mmcblk0 : 59,48 GiB, 63864569856 octets, 124735488 secteurs
Unités : secteur de 1 × 512 = 512 octets
Taille de secteur (logique / physique) : 512 octets / 512 octets
taille d'E/S (minimale / optimale) : 512 octets / 512 octets
Type d'étiquette de disque : dos
Identifiant de disque : 0x3ea770aa

Périphérique   Amorçage   Début      Fin Secteurs Taille Id Type
/dev/mmcblk0p1          4524032 30535679 26011648  12,4G  b W95 FAT32
```
The new partition can start at 30535680.

When I tried to create it from fdisk it broke the boot.

So I thought to mount it with losetup, but it's not available on the squashfs. It's in [busybox](https://busybox.net/downloads/binaries/1.28.1-defconfig-multiarch/), I downloaded the lastest armlv7 version and put it in `/userdata/system/bin/`

The partition can start just after the roms partition. 30535680 * 512 = 15634268160

Let's create the loop1 device (loop0 exists already) and prepare it :

```
/userdata/system/bin/busybox-armv7l losetup -o 15634268160 /dev/loop1 /dev/mmcblk0
mkfs.ext4 /dev/loop1
mkdir -p /userdata/extra
mount /dev/loop1 /userdata/extra
```

To mount it at boot, edit `postshare.sh` in the Batocera boot partition and add in the `start)` block:

```
/userdata/system/bin/busybox-armv7l losetup -o 15634268160 /dev/loop1 /dev/mmcblk0
/bin/mount /dev/loop1 /userdata/extra
```

Then unfortunately I wasn't able to store roms in multiple partitions. The various ways presented in Batocera documentation were not working, the roms were not showing up in Emule Station. Maybe something has been removed from this built too, or is not compatible with loop device.

So the sdcard space is there, accessible, but I still can't really use it.

## EMULATION STATION BOOTLOOP FIX

I noticed that changing the gamelist view style in Emulation Station create a bootlop. To fix that, I force the automatic style this way:
1) create a executable script file `/userdata/system/services/esfix`
```
#!/bin/bash
CONFIG_FILE="/userdata/system/configs/emulationstation/es_settings.cfg"
sed -i 's|<string name="GamelistViewStyle" value=".*" />|<string name="GamelistViewStyle" value="automatic" />|g' "$CONFIG_FILE"
sed -i 's|\(<string name="[^"]*\.defaultView" value="\)[^"]*\(.*\)|\1automatic\2|' "$CONFIG_FILE"
```
2) load the service `esfix` in batocera.conf, in `system.services=`

## Extracting the script.bin / script.fex

Following [CodeZombie instructions](https://gist.github.com/CodeZombie/db01684d349159f1391edb7bc37720fb), I extracted 2 valid fex.

From the image of the sdcard:

```
grep -obUaP "product\x00" ./r36s_fakeclone_orig.img
20239415:product
20439056:product
20442943:product
20520976:product
20525503:product
```

5 results. For each, substract 16 to the offsets (the "skip" param), extract the bin from there:

`dd if=r36s_fakeclone_orig.img of=script_1.bin bs=1 skip=20239399 count=131072 status=progress`

Try to convert the 5 bin to fex files:
`bin2fex ./script_1.bin > ./script_1.fex`

2 extracted bin were valid fex. Attached fex files. Note: RD36-v1.2 fex files are exactly the same than v1.2-2511.

The [forensic notes](https://gist.github.com/CodeZombie/9a89c669faec17c3d11eddb1eede2370) of CodeZombie's [GA36-MB-Linux repo](https://github.com/CodeZombie/GA36-MB-Linux) is an absolute goldmine ! I regret to found it only now !

## MOUNT ROMS PARTITION WIHT NOATIME : ALREADY BY DEFAULT

Checking on [these mods](https://github.com/douglaspands/R36S-GA36-V1.2-MODS-FIX), I saw his fix about noatime mount. It's already optimized by default on my device. Good for the sdcard !

```
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
TARGET                   SOURCE            FSTYPE   OPTIONS
/                        overlayfs:/overlay
│                                          overlay  rw,noatime,lowerdir=/overlay_root/vendor:/overlay_root/base,upperdir=/overlay_root/overlay,workdir=/overlay_root/
├─/proc                  proc              proc     rw,nosuid,nodev,noexec,relatime
├─/sys                   sysfs             sysfs    rw,nosuid,nodev,noexec,relatime
├─/dev                   none              devtmpfs rw,relatime,size=179792k,nr_inodes=44948,mode=755
│ ├─/dev/pts             devpts            devpts   rw,relatime,gid=5,mode=620
│ └─/dev/shm             tmpfs             tmpfs    rw,relatime,mode=777
├─/boot                  /dev/mmcblk0p5    vfat     ro,relatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,errors=remount-ro
├─/overlay               tmpfs             tmpfs    rw,relatime,size=131072k
│ ├─/overlay/base        /dev/mmcblk0p4    squashfs ro,noatime
│ └─/overlay/vendor      /dev/loop0        squashfs ro,relatime
├─/tmp                   tmpfs             tmpfs    rw,relatime
│ ├─/tmp/assets          overlayfs         overlay  rw,noatime,lowerdir=/usr/share/libretro/assets,upperdir=/userdata/assets,workdir=/userdata/.tmp/assets-workdir
│ ├─/tmp/shaders         overlayfs         overlay  rw,noatime,lowerdir=/usr/share/batocera/shaders,upperdir=/userdata/shaders,workdir=/userdata/.tmp/shaders-workdir
│ ├─/tmp/cores           overlayfs         overlay  rw,noatime,lowerdir=/usr/lib/libretro,upperdir=/userdata/cores,workdir=/userdata/.tmp/cores-workdir
│ ├─/tmp/cores-info      overlayfs         overlay  rw,noatime,lowerdir=/usr/share/libretro/info,upperdir=/userdata/cores-info,workdir=/userdata/.tmp/cores-info-work
│ ├─/tmp/datebase        overlayfs         overlay  rw,noatime,lowerdir=/usr/share/libretro/database,upperdir=/userdata/datebase,workdir=/userdata/.tmp/datebase-work
│ ├─/tmp/cheats          overlayfs         overlay  rw,noatime,lowerdir=/usr/share/batocera/cheats,upperdir=/userdata/cheats,workdir=/userdata/.tmp/cheats-workdir
│ ├─/tmp/overlays        overlayfs         overlay  rw,noatime,lowerdir=/usr/share/libretro/overlays,upperdir=/userdata/overlays,workdir=/userdata/.tmp/overlays-work
│ ├─/tmp/joypads         overlayfs         overlay  rw,noatime,lowerdir=/usr/share/libretro/autoconfig,upperdir=/userdata/joypads,workdir=/userdata/.tmp/joypads-work
│ ├─/tmp/apps            overlayfs         overlay  rw,noatime,lowerdir=/usr/share/emulationstation/apps,upperdir=/userdata/system/apps,workdir=/userdata/.tmp/apps-w
│ └─/tmp/emulators       overlayfs         overlay  rw,noatime,lowerdir=/usr/share/emulationstation/emulators,upperdir=/userdata/system/emulators,workdir=/userdata/.
├─/var                   tmpfs             tmpfs    rw,relatime
│ ├─/var/batocera_subdir_24d46ae9ca
│ │                      /dev/mmcblk0p7    vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro
│ ├─/var/batocera_subdir_fe39e5a02e
│ │                      /dev/mmcblk0p7    vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro
│ └─/var/batocera_subdir_264123b912
│                        /dev/mmcblk0p7    vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro
├─/run                   tmpfs             tmpfs    rw,relatime
├─/media                 tmpfs             tmpfs    rw,relatime
│ ├─/media/Volumn        /dev/mmcblk0p1    vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,errors=remount-ro
│ ├─/media/NO_LABEL      /dev/mmcblk0p3    vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,utf8,flush,errors=remount-ro
│ ├─/media/BATOCERA      /dev/mmcblk0p5    vfat     ro,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,errors=remount-ro
│ ├─/media/NO_LABEL_1    /dev/mmcblk0p7    vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro
│ └─/media/SHARE         /dev/mmcblk0p6    ext4     rw,noatime,data=ordered
├─/boot-res              /dev/mmcblk0p1    vfat     rw,relatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,errors=remount-ro
├─/userdata              /dev/mmcblk0p6    ext4     rw,noatime,data=ordered
│ ├─/userdata/roms       /dev/mmcblk0p7[/roms]
│ │                                        vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro
│ ├─/userdata/screenshots
│ │                      /dev/mmcblk0p7[/screenshots]
│ │                                        vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro
│ ├─/userdata/themes     /dev/mmcblk0p7[/themes]
│ │                                        vfat     rw,noatime,fmask=0022,dmask=0022,codepage=cp437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro
│ └─/userdata/extra      /dev/loop1        ext4     rw,relatime,data=ordered
└─/usr/share/emulationstation/themes
                         /dev/mmcblk0p6[/system-themes]
                                           ext4     rw,noatime,data=ordered
```

## FIXING THE LED: FAIL

The green led while playing is really annoying, too powerful. I put some tape on it as soon as I get the console. Then I tried to fix that, in vain.

`dmesg` shows errors :
```
[    0.530001] led_sysconfig_para: led_used script_get_item  err. 
[    0.536692] sunxi_led_init: led_sysconfig_para error
```

`/sys/class/leds/` is empty, and other interesting paths have no effects or are not writable.

Updating the .fex has no effects. Direct injection in GPIOs didn't worked.

I'll let the tape on...

## SOME VOLTAGE FROM THE ORIGINAL FIRMWARE

Comparing voltage to [CodeZombie reference](https://gist.github.com/CodeZombie/9a89c669faec17c3d11eddb1eede2370) :

```
for r in /sys/class/regulator/regulator.*; do
     printf "%-15s current: %s | min: %s | max: %s \n" "$(cat $r/name 2>/dev/null)" "$(cat $r/microvolts 2>/dev/null)" "$(cat $r/min_microvolts 2>/dev/null)" "$(cat $r/max_microvolts 2>/dev/null)"
done
```
```
dummy           current:  | min:  | max:  
axp22_dcdc1     current: 3000000 | min: 1600000 | max: 3400000 
axp22_dldo1     current: 700000 | min: 700000 | max: 3300000 
axp22_dldo2     current: 700000 | min: 700000 | max: 3300000 
axp22_dldo3     current: 2800000 | min: 700000 | max: 3300000 
axp22_dldo4     current: 700000 | min: 700000 | max: 3300000 
axp22_eldo1     current: 700000 | min: 700000 | max: 3300000 
axp22_eldo2     current: 1800000 | min: 700000 | max: 3300000 
axp22_eldo3     current: 700000 | min: 700000 | max: 3300000 
axp22_dc5ldo    current: 1100000 | min: 700000 | max: 1400000 
axp22_ldoio0    current: 3800000 | min: 700000 | max: 3300000 
axp22_ldoio1    current: 3800000 | min: 700000 | max: 3300000 
axp22_dcdc2     current: 1100000 | min: 600000 | max: 1540000 
axp22_dc1sw     current: 700000 | min: 0 | max: 0 
axp22_dcdc3     current: 1240000 | min: 600000 | max: 1860000 
axp22_dcdc4     current: 1100000 | min: 600000 | max: 1540000 
axp22_dcdc5     current: 1500000 | min: 1000000 | max: 2550000 
axp22_rtc       current: 3000000 | min: 3000000 | max: 3000000 
axp22_aldo1     current: 3000000 | min: 700000 | max: 3300000 
axp22_aldo2     current: 2500000 | min: 700000 | max: 3300000 
axp22_aldo3     current: 3000000 | min: 700000 | max: 3300000
```
same min/max, but a new aldo3 here.

## IDEAS / TODO / ROADMAP
- ~~Checking the exact hardware specs, especially the RAM~~
- ~~Investigating the swap. It looks like it's in a file actually. I would like to try Zram instead.~~
- ~~Resizing the roms partition: KO~~
- Removing the ArkOS misleading and fake references.
- Trying to make the Batocera ports working
- Fixing few bugs (translation typo, wifi stays in 'off', ~~favorites games added with "Y" are forgotten : OK finally~~...)
- Reproducing the initial Batocera config and built, to be able to update it in the squashfs
- Reproducing the booting chain, config and compilation (U-Boot / Sunxi)
- Testing other OS: [GoodluckOS](https://github.com/CodeZombie/goodluckOS) looks interesting but it doesn't run on my device actually
