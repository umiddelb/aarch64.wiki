##Download rootfs image

    curl -sSL http://mirror.centos.org/altarch/7/isos/aarch64/CentOS-aarch64.img.xz | unxz > CentOS-aarch64.img

##Compile C2 BSP kernel with xfs support (enabled in latest HK C2 kernel sources)
```
git clone --depth 1 --single-branch -b odroidc2-3.14.y https://github.com/hardkernel/linux.git
cd linux
make odroidc2_defconfig
make clean
make -j 8 Image dtbs modules
sudo rm -rf /boot/kernel.d/test
sudo mkdir -p /boot/kernel.d/test
sudo cp System.map arch/arm64/boot/Image arch/arm64/boot/dts/*.dtb /boot/kernel.d/test
sudo cp .config /boot/kernel.d/test/config
sudo make modules_install
sudo make firmware_install
sudo make headers_install INSTALL_HDR_PATH=/usr
kver=`make kernelrelease`
cd /boot
sudo rm -f config-${kver}
sudo ln -s kernel.d/test/config config-${kver}
sudo update-initramfs -c -k ${kver}
sudo mkimage -A arm64 -O linux -T ramdisk -a 0x0 -e 0x0 -n initrd.img-${kver} -d initrd.img-${kver} uInitrd-${kver}
sudo mv initrd.img-${kver} kernel.d/test
sudo mv uInitrd-${kver} kernel.d/test/uInitrd
sudo rm config-${kver}
sudo cp /boot/kernel.d/test/* /media/boot/
```

##Reboot

##Install parted & kpartx
    sudo apt-get install -y parted kpartx

##Examine the CentOS image
```
$ /sbin/parted -s CentOS-aarch64.img unit b print
Model:  (file)
Disk /home/debian/CentOS-aarch64.img: 12884901888B
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start        End           Size         File system  Name                  Flags
 1      1048576B     105906175B    104857600B   fat16        EFI System Partition  boot, esp
 2      105906176B   525336575B    419430400B   xfs          Linux filesystem
 3      525336576B   2622488575B   2097152000B               Linux swap
 4      2622488576B  12479102975B  9856614400B  xfs          Linux filesystem
```

##Initialize loopback device
    sudo kpartx -g -a -v CentOS-aarch64.img

##Mount CentOS rootfs
    sudo mount -t xfs /dev/mapper/loop0p4 /mnt

##Copy rootfs contents to destination device
```
cd /mnt
sudo find . | sudo cpio -dump /media/target
```

##Nuke root password in `/media/target/etc/shadow`

##Modify `/media/target/etc/fstab`
```

#
# /etc/fstab
# Created by anaconda on Fri Mar 25 11:30:18 2016
#
# Accessible filesystems, by reference, are maintained under '/dev/disk'
# See man pages fstab(5), findfs(8), mount(8) and/or blkid(8) for more info
#
UUID=71a042a2-9217-473a-bf77-b3cce24f3668 /                       ext4     defaults        0 0
```


##Install BSP C2 kernel
```
cd linux
sudo mkdir -p /media/target/boot/kernel.d/odroid-c2_3.14.29
sudo cp System.map arch/arm64/boot/Image arch/arm64/boot/dts/*.dtb /media/target/boot/kernel.d/odroid-c2_3.14.29
sudo cp .config /media/target/boot/kernel.d/odroid-c2_3.14.29/config
sudo make modules_install INSTALL_MOD_PATH=/media/target
sudo make firmware_install INSTALL_MOD_PATH=/media/target
sudo make headers_install INSTALL_HDR_PATH=/media/target/usr
kver=`make kernelrelease`
cd /boot
sudo rm -f config-${kver}
sudo ln -s kernel.d/test/config config-${kver}
sudo update-initramfs -c -k ${kver}
sudo mkimage -A arm64 -O linux -T ramdisk -a 0x0 -e 0x0 -n initrd.img-${kver} -d initrd.img-${kver} uInitrd-${kver}
sudo mv initrd.img-${kver} /media/target/boot/kernel.d/odroid-c2_3.14.29
sudo mv uInitrd-${kver} /media/target/boot/kernel.d/odroid-c2_3.14.29/uInitrd
sudo rm config-${kver}
```

##Reboot to CentOS 7 and have fun

##Post processing
```
sudo timedatectl set-timezone Europe/Berlin
sudo localectl set-locale LANG=en_GB.UTF-8
sudo hostnamectl set-hostname c2 --static
sudo hostnamectl set-hostname "ODROID-C2" --pretty
sudo yum update
sudo yum install -y bc dtc iw lzop rcs screen sysfsutils usbutils wget

sudo echo '[warning:fedora24]' >/etc/yum.repos.d/Fedora24Repo.repo
sudo echo 'name=fedora' >>/etc/yum.repos.d/Fedora24Repo.repo
sudo echo 'mirrorlist=http://mirrors.fedoraproject.org/mirrorlist?repo=fedora-24&arch=$basearch' >>/etc/yum.repos.d/Fedora24Repo.repo
sudo echo 'enabled=0' >>/etc/yum.repos.d/Fedora24Repo.repo
sudo echo 'gpgcheck=1' >>/etc/yum.repos.d/Fedora24Repo.repo
sudo echo 'gpgkey=https://getfedora.org/static/030D5AED.txt' >>/etc/yum.repos.d/Fedora24Repo.repo

sudo yum install -y gcc most ntfs-3g uboot-tools --enablerepo=warning:fedora24
sudo yum install -y gcc cpufrequtils --enablerepo=warning:fedora23
sudo mv /etc/fw_env.config /etc/fw_env.config.rpmdefault
echo "/dev/mmcblk0 0xB4000 0x8000" > /etc/fw_env.config
yum clean all

# Packages missing in CentOS 7, and messing up if installed from fc24 or fc23 
- wireless-tools

# Packages completely missing
- exfat-utils
- exfat-fuse (?) 

#to be translated
i_kernel_odroid_c2
```