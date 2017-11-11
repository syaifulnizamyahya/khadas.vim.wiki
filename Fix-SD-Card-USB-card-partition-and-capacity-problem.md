## Fix SD card/USB card partition and capacity problem

1. Open Command Prompt
1. Type `diskpart` 

![](https://i.imgur.com/3J4p1qM.png)

1. In diskpart, type `list disk` 

![](https://i.imgur.com/MyGevKQ.png)

1. Select the disk you want to fix by typing `select disk X`, where **X** is your disk number. 

![](https://i.imgur.com/orQX3D9.png)

1. Type `clean`. 

![](https://i.imgur.com/sIBHDkk.png)

1. Open `Create and format hard disk partitions`. 

![](https://i.imgur.com/pq4Pwr3.png)

1. Your disk should be marked as `Unallocated`. Right click and select `New Simple Volume` 

![](https://i.imgur.com/C3jBW4l.png)

1. Choose `Next`. 

![](https://i.imgur.com/Lx62V85.png)

1. Configure or just choose `Next` for default values. 

![](https://i.imgur.com/tP8zPoc.png)

1. Configure or just choose `Next` for default values. 

![](https://i.imgur.com/IjP4QDu.png)

1. Configure or just choose `Next` for default values. 

![](https://i.imgur.com/T6JnnBD.png)

1. Choose `Finish`. 

![](https://i.imgur.com/CFRB1Gk.png)

1. Your SD Card/USB drive should be fixed.