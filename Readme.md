# Ohana NAS

My attempt at creating a multi generational Netwok Attached Storage. The goal is to provide a family NAS that will store the pictures for many years to come. I do not care for high speed, just resilient storage.

## Components

1. Main computer: Raspberry Pi 4/5, or Orange Pi 4/5. I already have a Raspberry pi 4 and a spare one. At some point this can be upgraded if needed.
2. Two pieces of USB SSD/NVME in RAID1 mode. The USB3.1 SSD is fast enough for my use case, so two of them mirrored are OK to make sure data is not lost even if one fails.
3. Micro SD card for boot only. It is rarely written to, so should last a long time and is simple enough to replace.
4. 5V power supply

## Setting up 

1. Burn a debian based OS to Micro SD. I used Armbian.
2. Prepare 2 external USB drives to be used in RAID1 mode. The partition size needs to be the same. Plug in only one.
3. Update the OS and install mdmadm and rsync: 
    
    sudo apt update
    sudo apt upgrade
    sudo apt install mdadm rsync

4. Identify the USB drive:

    lsblk -o NAME,SIZE,TYPE,MOUNTPOINT

The response is something like:

    NAME          SIZE TYPE  MOUNTPOINT
    sda         238.5G disk
    └─sda1      234.4G part
    mmcblk0      14.8G disk
    ├─mmcblk0p1   256M part  /boot/firmware
    └─mmcblk0p2  14.4G part


You should figure out from there which drive is the external one. In my case it is /dev/sda. 
It needed to be formated as ext4. I used only about 98% of it to ensure the second drive was at least as big to enable proper RAID synchronization.

5. Create a “degraded” RAID-1 array:

    sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sda1 missing

6. Format it and mount:

    sudo mkfs.ext4 /dev/md0
    sudo mkdir /mnt/rootfs
    sudo mount /dev/md0 /mnt/rootfs

7. Copy the OS from Micro SD to sda1:

    sudo rsync -aAXv / --exclude={"/boot/*","/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found"} /mnt/rootfs/

8. Save RAID metadata:

    sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
    sudo update-initramfs -u

9. Check the raid partition UUID:

    sudo blkid /dev/md0

Note the UUID (something like UUID=abcd-1234).

10. Adjust FSTAB to use it as root:

    sudo nano /mnt/rootfs/etc/fstab

Replace the root (/) line UUID with the UUID you noted.

11. Power off the computer and unplug the micro SD card. Insert it in another computer and edit /boot/firmware/cmdline.txt.
It should contain something like:

    console=serial0,115200 console=tty1 loglevel=1 root=LABEL=armbi_root rootfstype=ext4 fsck.repair=yes rootwait logo...

Replace the 'root=LABEL=armbi_root' with 'root=UUID=<the_noted_UUID>'

12. Plug the micro SD back into the NAS computer and boot. It should now boot from the RAID drive. To check, run:

    findmnt /

You should get something like:

    TARGET SOURCE FSTYPE OPTIONS / /dev/md0 ext4 rw,relatime,errors=remount-ro,commit=120

The part with '/dev/md0' is confirmation thet it boots from the RAID partition.

## Next Steps

Still considering this idea. Perhaps there is a better one.
