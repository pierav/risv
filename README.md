# RIS-V : risc-v without c

Repository containing the commands to build a software stack for a RISC-V machine that does not support the C extension.

The software stack includes:

* Debian or BusyBox
* Linux
* OpenSBI

# 0) Build toolchain

It is necessary to have a toolchain built without the C extension in order to statically or dynamically link Linux applications (in user mode), because the libc must be compiled without C-extension instructions.

```sh
git clone https://github.com/riscv-collab/riscv-gnu-toolchain
cd riscv-gnu-toolchain
# Build here without C
./configure --prefix=`realpath ..` --with-arch=rv64imafd
make linux -j$(nproc)

# Optionnal: build for softfloat
# --with-abi=lp64       : not lp64d
# --enable-multilib=no  : avoids accidental hard-float builds
```

# 1) Build Buzybox

```sh
export CROSS_COMPILE=<TOOLCHAIN_PATH>/bin/riscv64-unknown-linux-gnu-
export ARCH=riscv

git clone https://git.busybox.net/busybox
cd busybox
git checkout 1_34_1 # Stable
make menuconfig
# Disable C extension
# Set CONFIG_EXTRA_CFLAGS="-march=rv64imafd_zicsr_zifencei"

# Build in static
LDFLAGS=--static CFLAGS=-g make -j 8

# Optionnal: build with softfloat
# CFLAGS="-march=rv64ima -mabi=lp64"
```

Check with qemu (user mode):
```sh
qemu-riscv64 busybox
# BusyBox v1.34.1 (2025-10-28 16:10:52 CET) multi-call binary.
# BusyBox is copyrighted by many authors between 1998-2015.
# Licensed under GPLv2. See source distribution for detailed
# copyright notices.

# Usage: busybox [function [arguments]...]
```

## 1.1) Build Initramfs


```sh
# Build ramdisk
mkdir initramfs
cd initramfs

# Setup defaults binaries
LDFLAGS=--static CFLAGS=<> make -C ../busybox install CONFIG_PREFIX=../initramfs

tree ../initramfs
# initramfs
# ├── bin
# │   ├── arch -> busybox
# │   ├── ash -> busybox
# │   ├── base32 -> busybox
# │   ├── base64 -> busybox
# │   ├── busybox
# │   ├── cat -> busybox
# ...

# Copy the lib you want
mkdir lib
cp $TOOLCHAIN_PATH/sysroot/ld-linux-riscv64-lp64d.so.1 lib/ # (optional)
# ...

# Needed for buzybox
mkdir dev
fakeroot # Create fake nodes
mknod dev/sda b 8 0 
mknod dev/console c 5 1

# Setup init script
vim init
# write:
# ------ begin ------
#!/bin/busybox sh
echo "Hello"
mount -t devtmpfs  devtmpfs  /dev
setsid cttyhack sh
# ------ end ------

chmod +x init

# Build cpio
find . -print0 | cpio --null -ov --format=newc | gzip -9 > ../initramfs.cpio.gz
exit # Leave fakeroot

```

# 2) Build Linux


```sh
# Setup
export MYCPIO=`realpath initramfs.cpio.gz`
export CROSS_COMPILE=<TOOLCHAIN_PATH>/bin/riscv64-unknown-linux-gnu-
export ARCH=riscv
export MYCPIO=`realpath initramfs.cpio.gz`
# Clone
git clone https://github.com/torvalds/linux.git --depth 1 --branch v6.18-rc2
make -C linux menuconfig
vim linux/.config
# 1) Enable  : CONFIG_NONPORTABLE
# 2) Disable : CONFIG_EFI
# 3) Disable : CONFIG_RISCV_ISA_C
# 4) Set     : CONFIG_INITRAMFS_SOURCE="${MYCPIO}"
# 5) Set     : CONFIG_CMDLINE="earlyprintk earlycon rootfstype=ramfs"
make -C linux -j$(nproc)
```

Check with qemu (kernel mode)
```sh
qemu-system-riscv64 -nographic -machine virt -m 10g -kernel linux/arch/riscv/boot/Image
```

# 3) Build OpenSBI


```sh
# OpenSBI config
export CROSS_COMPILE=<TOOLCHAIN_PATH>/bin/riscv64-unknown-linux-gnu-
export PLATFORM_RISCV_ISA=rv64imafd_zicsr_zifencei
export PLATFORM=generic
export FW_TEXT_START=0x80000000
export PLATFORM_RISCV_XLEN=64
export FW_PAYLOAD=y
export V=1
export FW_PAYLOAD_PATH=`realpath linux/arch/riscv/boot/Image`

# Setup project
git clone https://github.com/riscv-software-src/opensbi
cd opensbi
git checkout v1.7


vim platform/generic/objects.mk
# FIX FDT @ if needed -> FW_JUMP_FDT_OFFSET=0x8200000

make

# Copy final bin
cd ..
cp opensbi/build/platform/generic/firmware/fw_payload.elf .
```


Check with qemu (bios mode)
```sh
qemu-system-riscv64 -nographic -machine virt -m 10g -bios fw_payload.elf
```

Check with spike with C disabled:
```sh
spike --isa=RV64IMAFD_zicntr /workx/RISV/fw_payload.elf
```
