Update firmware via SD card

1. Download image file [here](http://docs.khadas.com/basics/FirmwareResources/) As of writing, this is the latest official Android [VIM2_Nougat_V171028.7z](http://www.mediafire.com/file/aopc62kcho6qhc4/VIM2_Nougat_V171028.7z). 
1. Extract the image file. You should get an *.img file.
1. Download [Burn Card Maker](http://www.mediafire.com/file/u349mo760o1dt6i/Burn_card_maker_V2.0.2_20150617_en.7z) and run it.
1. Change language. 
  ![](https://i.imgur.com/DBd8M6m.png)
1. Select SD card drive. ![](https://i.imgur.com/of0TwtP.png)
1. Enable `To Partition and Format`. ![](https://i.imgur.com/Fm7JlHY.png)
1. Click 'Open' and select the image file you extracted in the previous steps. ![](https://i.imgur.com/GWcmMPI.png)
1. Click 'Make'. ![](https://i.imgur.com/GWcmMPI.png)
1. Click 'Ok'. ![](https://i.imgur.com/fNgl9fR.png)
1. Click 'Start'. ![](https://i.imgur.com/hR8Cnwg.png)
1. Click 'OK'. ![](https://i.imgur.com/IQPvuAx.png)
1. Click 'OK'. ![](https://i.imgur.com/pyNOpZI.png)
1. Click 'Close'. ![](https://i.imgur.com/whZhRCH.png)
1. Wait for the burning process. ![](https://i.imgur.com/AfdRP9l.png)
1. Click 'OK'. Burn complete. ![](https://i.imgur.com/bRr1cQQ.png)
1. Insert SD card into Khadas Vim. Connect HDMI. Connect USB-C. Khadas VIM should powered up.
1. Enter upgrade mode.
1.1. Hold Power button on Khadas Vim.
1.1. While Power button still on hold, press Reset button so Khadas Vim can reboot.
1.1. Keep holding Power button for 3 seconds, then unhold Power button. Khadas Vim should upgrade the firmware with the firmware in the CD card.