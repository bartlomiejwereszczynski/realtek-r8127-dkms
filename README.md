# Realtek r8127 DKMS

This provides Realtek r8127 driver in DKMS way so that you can keep the latest driver even after the kernel upgrade.

## Before use

This DKMS package is for Realtek RTL8127 (r8127 in module name) Ethernet, which is designed for the PCI interface.

## Installation

### autorun.sh

Using the `autorun.sh` script that Realtek provides on their original driver package. This is **not installed as a DKMS**, only efforts to the current kernel.

Download or clone this repository and move to the extracted directory, then run the script.

```bash
sudo ./autorun.sh
```

### dkms-install.sh

This script is from aircrack-ng team. You can install the DKMS module by a simple command.

Download or clone this repository and move to the extracted directory, then run the script.

```bash
sudo ./dkms-install.sh
```

## Verify the module is loaded successfully

After installing the DKMS package, you may not be able to use the new `r8127` module on the fly. This because the existing `r8169` module will be loaded priority to `r8127` so that it prevents working of the `r8127` module.

Check if the `r8169` module loaded currently.

```bash
lsmod | grep -i r8169
```

If there is a result, maybe the `r8127` module wasn't loaded properly. You can check out modules currently in use via `lspci -k` or `dmesg` too.

To use the `r8127` module explicitly you can add the `r8169` module to not be loaded by adding it to a blacklist file.

Enter the following command to configure the blacklist.

```bash
sudo tee -a /etc/modprobe.d/blacklist-r8169.conf > /dev/null <<EOT
# To use r8127 driver explicitly
blacklist r8169
EOT
```

To apply the new blacklist to your kernel, update your initramfs via

```bash
sudo update-initramfs -u
```

Finally, reboot to take effect.

> - If you need to load both r8169 and r8127, maybe removing r8127 firmware could make it work. Please enter `sudo rm -f /lib/firmware/rtl_nic/rtl8127*` to remove all the r8127 firmwares on the system. But it is just a workaround, you should have to do this every time installing the new kernel version or new Linux firmware.

## LICENSE

GPL-2 on Realtek driver and the debian packaging.

## References

- [Realtek r8127 driver release page](https://www.realtek.com/Download/List?cate_id=584)
