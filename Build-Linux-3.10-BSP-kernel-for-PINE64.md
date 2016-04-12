# Build Linux kernel

```
#!/bin/sh
set -ex
git clone --depth 1 --single-branch -b pine64-hacks-1.2 https://github.com/longsleep/linux-pine64
cd linux-pine64
curl -sSL https://github.com/longsleep/build-pine64-image/raw/master/blobs/pine64.dts > linux-pine64/arch/arm64/boot/dts/sun50i-a64-pine64-plus.dts
cd linux-pine64
make sun50iw1p1smp_linux_defconfig
make clean
make -j 4 Image sun50i-a64-pine64-plus.dtb modules
```

# Install Linux kernel on local system

```
sudo cp arch/arm64/boot/dts/sun50i-a64-pine64-plus.dtb arch/arm64/boot/Image /boot/pine64
sudo make modules_install
sudo make firmware_install
sudo make headers_install INSTALL_HDR_PATH=/usr
```

# Update initial ramdisk archive

```
kver=`make kernelrelease`
sudo cp .config /boot/${kver}.config
sudo update-initramfs -c -k ${kver}
sudo mv initrd.img-${kver} /boot/initrd.img

```