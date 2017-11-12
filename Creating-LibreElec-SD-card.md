1. Download LibreElec image by balbes150. The latest as of writing is, LibreELEC-S905.aarch64-17.4_20171102-KVIM.img.gz. Make sure to download the image with *KVIM* (image built specifically for Khadas Vim)
1. Download and run LibreELEC.USB-SD.Creator.Win32.exe
1. Click select file and select LibreElec image. ![](https://i.imgur.com/lORBL0w.png)
1. Select your USB stick or SD card
1. Click Write.
1. Click Yes. ![](https://i.imgur.com/4Hk2tEn.png)
1. Wait for image writing to complete.
1. When Windows ask to format the drive, **DON'T FORMAT THE DRIVE**.
1. Go to the SD card folder. ![](https://i.imgur.com/7bkK2AY.png)
1. Rename remote.conf.vim to remote.conf
1. Remove SD card from your pc and put it in Khadas Vim.
1. Power up Khadas Vim.

Launch Android, go to the updates and install aml_autoscript.zip from the memory card. In this way, you activate multi-boot.
Reboot the system without removing the memory card. Libreelec loads.
I hope I understood you correctly and correctly explained.

Download fixed s905_autoscript from
Rename the file
s905_autoscript
to
s905_autoscript_data_to_sd
Rename the file
s905_autoscript_data_to_emmc
to
s905_autoscript

