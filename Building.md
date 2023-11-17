To to set up the build environment, please use a Ubuntu 22.04 machine, then install the below packages:

```
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu bison \
qemu-user-static qemu-system-arm qemu-efi u-boot-tools binfmt-support \
debootstrap flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
udev dosfstools uuid-runtime git-lfs device-tree-compiler python2 python3 \
python-is-python3 fdisk bc debhelper python3-pyelftools python3-setuptools \
python3-distutils python3-pkg-resources swig libfdt-dev libpython3-dev
```

To checkout the source and build:

```
git clone https://github.com/mixtile-rockchip/ubuntu-rockchip.git
cd ubuntu-rockchip
```

Switch to the branch of mixtile-core3588e
```
git checkout mixtile-core3588e
sudo ./build.sh --board=mixtile-core3588e
```

The generated image file is in the images folder, including xz compressed packages of the server version and desktop version.
```
tree images/
images/
├── ubuntu-22.04.3-preinstalled-desktop-arm64-mixtile-core3588e.img.xz
├── ubuntu-22.04.3-preinstalled-desktop-arm64-mixtile-core3588e.img.xz.sha256
├── ubuntu-22.04.3-preinstalled-server-arm64-mixtile-core3588e.img.xz
└── ubuntu-22.04.3-preinstalled-server-arm64-mixtile-core3588e.img.xz.sha256
```