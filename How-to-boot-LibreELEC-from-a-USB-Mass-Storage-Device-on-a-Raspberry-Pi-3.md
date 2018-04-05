## How to boot LibreELEC from a USB Mass Storage Device on a Raspberry Pi 3
This tutorial, greatly inspired by [this one](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bootmodes/msd.md), explains how to boot LibreELEC on your Raspberry Pi 3 from a USB mass storage device such as a flash drive or USB hard disk. Be warned that this feature is experimental and does not work with all USB mass storage devices.
### Program USB Boot Mode
This step is not required for Raspberry Pi 3 Model B+, for which USB boot mode is enabled by default.

Before a Raspberry Pi 3 will boot from a mass storage device, it needs to be booted from an SD card with a config option to enable USB boot mode. This will set a bit in the OTP (One Time Programmable) memory in the Raspberry Pi SoC that will enable booting from a USB mass storage device. Once this bit has been set, the Rasbperry Pi 3 will be able to boot from either the SD card or from a USB mass storage device. Note that any change you make to the OTP is permanent and cannot be undone.

You can use any SD card running LibreELEC to program the OTP bit. If you don't have such an SD card then you can install LibreELEC in the normal way - see [Installation of LibreELEC](https://wiki.libreelec.tv/libreelec_usb-sd_creator).

Boot LibreELEC from the SD card, ssh into LibreELEC and then enable USB boot mode with this code:
```
mount -o remount,rw /flash
echo program_usb_boot_mode=1 | sudo tee -a /flash/config.txt
```

This adds `program_usb_boot_mode=1` to the end of `/flash/config.txt`. Reboot the Raspberry Pi with `reboot`, then check that the OTP has been programmed with:
```
vcgencmd otp_dump | grep 17:
17:3020000a
```
Ensure the output `0x3020000a` is shown. If it is not, then the OTP bit has not been successfully programmed.

If you wish, you can remove the `program_usb_boot_mode` line from config.txt, so that if you put the SD card in another Raspberry Pi, it won't program USB boot mode. Make sure there is no blank line at the end of config.txt. You can edit config.txt using the nano editor using the commands:
```
mount -o remount,rw /flash
nano /flash/config.txt
```
### Prepare the USB mass storage device
Follow the instructions here to install LibreELEC to a USB mass storage device with the LibreELEC USB-SD Creator tool, in the same way that you would for an SD card. Remember to select the drive that corresponds to your USB mass storage device.

The LibreELEC USB-SD Creator tool still creates a boot partition for a SD card. To correct this, edit the cmdline.txt of the newly created LIBREELEC partition as follows:
```
boot=/dev/sda1 disk=/dev/sda2 quiet
```
If you intend to use additional USB mass storage devices, edit cmdline.txt of the LIBREELEC partition to use the universally unique identifiers of the partitions:
```
boot=UUID=... disk=UUID=... quiet
```
Once you have prepared your USB mass storage device, remove it from your computer and insert it into your Raspberry Pi 3.
### Boot your Raspberry Pi 3 from the USB mass storage device
Remove the SD card, attach the USB mass storage device to your Raspberry Pi 3 and power it up. After between five and ten seconds the Raspberry Pi 3 should begin booting, and display the rainbow splash screen on an attached screen.
### Remarks
As already mentioned, this feature will not work with all USB mass storage devices. Moreover, in configurations where other USB devices are connected (DVB tuners, card readers, etc.), LibreELEC may not boot, halt or reboot.