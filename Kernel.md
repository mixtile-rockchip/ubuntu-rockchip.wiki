## Compile the Linux Kernel Separately

```bash
sudo ./build.sh -b mixtile-core3588e -k
```

## Freeze Kernel Updates

1. Mark the kernel packages to be held.
```bash
sudo apt-mark hold linux-image-5.10.160-rockchip linux-headers-5.10.160-rockchip
```

