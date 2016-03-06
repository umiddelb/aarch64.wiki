# Build Linux kernel

```
#!/bin/sh
set -ex
git clone --depth 1 --single-branch -b pine64-hacks-1.2 https://github.com/longsleep/linux-pine64
curl -sSL https://github.com/longsleep/build-pine64-image/raw/master/blobs/pine64.dts > linux-pine64/arch/arm64/boot/dts/sun50i-a64-pine64-plus.dts
curl -sSL https://android.googlesource.com/platform/system/core/+archive/master/mkbootimg.tar.gz | tar -xzvf - mkbootimg
cd linux-pine64
make sun50iw1p1smp_linux_defconfig
make clean
make -j 4 Image sun50i-a64-pine64-plus.dtb modules
../mkbootimg --kernel arch/arm64/boot/Image --base 0x40000000 --kernel_offset 0x01080000 --board Pine64 --pagesize 2048 -o arch/arm64/boot/kernel.img
```

# Install Linux kernel on local system

```
sudo cp arch/arm64/boot/dts/sun50i-a64-pine64-plus.dtb arch/arm64/boot/kernel.img /boot
sudo make modules_install
sudo make firmware_install
sudo make headers_install INSTALL_HDR_PATH=/usr
```

# Create Linux kernel tar archive

```
sudo rm -rf ../rootfs
sudo mkdir -p ../rootfs/boot
sudo mkdir -p ../rootfs/lib
sudo mkdir -p ../rootfs/usr
sudo cp arch/arm64/boot/dts/sun50i-a64-pine64-plus.dtb arch/arm64/boot/kernel.img ../rootfs/boot
sudo make modules_install INSTALL_MOD_PATH=../rootfs
sudo make firmware_install INSTALL_MOD_PATH=../rootfs
sudo make headers_install INSTALL_HDR_PATH=../rootfs/usr
kver=`make kernelrelease`
sudo mkdir ../rootfs/lib/modules/${kver}/kernel/extramodules
sudo cp ../mali.ko ../rootfs/lib/modules/${kver}/kernel/extramodules
sudo depmod -b ../rootfs ${kver}
sudo tar --numeric-owner -C ../rootfs -cJpf ../linux-${kver}-p64.tar.xz boot usr lib
```