# BURNING THE SYSTEM IMAGE
This document has been prepared based on MYIR’s official documentation for the T113-i platform. \
MYIR: https://en.myir.cn/T113/76.html \
FOR FILE: support@demsay.com

## 💽 _Create SD Card Image_
You need to use the Windows operating system to load the image file onto the SD card and integrate it into the development board.

**Requirements :**
- SD card (not less than 8G)
- MYD-YT113X Development Board
- Create image tool PhoenixCard (path: \03_Tools\myir tools)
- PC$ cd $HOME/T113X/auto-t113x-linux/out (where your own image file is)

 | Image Name| Package Name | Applicable core boards |
| ------ | ------ | ------ | 
| myir-image-yt113i-core | myir-image-yt113i-core.img | MYC-YT113i-4E512D / MYC-YT113i-8E1D |
| myir-image-yt113i-full | myir-image-yt113i-full.img | MYC-YT113i-4E512D / MYC-YT113i-8E1D |

### 💾 Making an SD card bootloader
#### 1) Modify the configuration file to make the SD image

At the moment, the SDK-generated image is not compatible with SD card boot. To enable it, you must adjust the following configuration.

```sh
PC$ cd $HOME/T113X/auto-t113x-linux/device/config/chips/t113/configs/myir-image-yt113i-full
PC$ $HOME/T113X/auto-t113x-linux/device/config/chips/t113/configs/ myir-image-yt113i-full$ 
vim sys_config.fex
……
;----------------------------------------------------------------------------------
;storage_type = boot medium, 0-nand, 1-sd, 2-emmc, 3-nor, 4-emmc3, 5-spinan
d -1(defualt)auto scan
;----------------------------------------------------------------------------------
[target]
storage_type   = 1
burn_key       = 0
;----------------------------------------------------------------------------------
PC$ $HOME/T113X/auto-t113x-linux/device/config/chips/t113_i/configs/myir-image-yt113i-full/longan$ vim
#kernel command arguments
earlycon=uart8250,mmio32,0x02501400
initcall_debug=0
console=ttyAS5,115200
nand_root=ubi0_5
mmc_root=/dev/mmcblk1p5
mtd_name=sys
rootfstype=ubifs,rw
init=/init
loglevel=7
……..
```
**Set storage_type = 1 and burn_key = 0.**

#### SD boot image burning steps

**1.** Copy the PhoenixCard_.zip file from the user profile tools directory to any desired location in Windows.
**2.** Extract the archive and open the PhoenixCard directory.
**3.** Double-click on PhoenixCard.exe to launch the program.
**4.** Insert a 16GB SD card into the Windows PC using an SD card reader.
**5.** In the PhoenixCard tool:
- Select the Firmware path.
- Choose the Boot Card option.
- Click the Burn Card button.

**6.** Wait until the process completes automatically. A completion message will appear indicating that the card burning is finished.
**7.** Once completed, the SD card booter is successfully created. Insert the SD card into the SD card slot (J5) of the eMMC or NAND board, then power on the development board to start the system.

### 📀 Making an SD card burner
#### 1) Production card

This method is designed for mass production burn-in. The system image is written to the onboard eMMC or SPI NAND through the SD card. Please follow the steps below:
**1.**  Open the PhoenixCard program in Windows.
**2.** Insert a 16GB SD card into the computer using an SD card reader.
**3.** In the PhoenixCard tool:
- Select the Firmware path.
- Choose the Mass Production Card option.
- Click the Burn Card button.

**4.** Wait until the process finishes automatically. A completion message will confirm that the burn-in process is done.
**5.** Once finished, the SD card can be used to write the system to the onboard eMMC or SPI NAND of the development board.

#### 2) Verify eMMC boot

**1.** Insert the SD burner card into the SD card slot (J5) of the eMMC or NAND board.
**2.** Power on the development board and wait until the burning process is completed.
**3.** Once finished, power off the board, remove the SD card, and restart the development board.
⚠️ Note:
- If the development board is restarted without removing the SD card, the image will be written again.
- During the burn-in process, only part of the important output information is displayed. The final “Flash Success” message indicates that the burning is successfully completed.
- The displayed process messages may differ between eMMC and NAND boards, but both will show the final “Flash Success” message once completed.

```sh
[07.110]begin to download part boot
partdata hi 0x0
partdata lo 0x1423000
sparse: bad magic
[09.469]successed in writting part boot
origin_verify value = 262bacf0, active_verify value = 262bacf0
[09.959]successed in verify part boot
[09.963]successed in download part boot
[09.966]begin to download part rootfs
partdata hi 0x0
partdata lo 0xf962f40
chunk 0(8515)
chunk 1(8515)
chunk 2(8515)
chunk 3(8515)
chunk 4(8515)
chunk 5(8515)
chunk 6(8515)
chunk 7(8515)
chunk 8(8515)
chunk 9(8515)
chunk 10(8515)
......
[84.409]successed in downloading boot0
current bitmap buffer size is 0 and new bitmap size is 483.
pitch abs is 21 and glyph rows is 23.
current bitmap buffer size is 483 and new bitmap size is 529.
pitch abs is 23 and glyph rows is 23.
CARD OK
[84.431]sprite success
sprite_next_work=3
next work 3
SUNXI_UPDATE_NEXT_ACTION_SHUTDOWN
sunxi board shutdown
[87.441][mmc]: mmc exit start
[87.459][mmc]: mmc 2 exit ok
*** Flash Success ***
*** Flash Success ***
*** Flash Success ***
```

   [dill]: <https://github.com/joemccann/dillinger>
   [git-repo-url]: <https://github.com/joemccann/dillinger.git>
   [john gruber]: <http://daringfireball.net>
   [df1]: <http://daringfireball.net/projects/markdown/>
   [markdown-it]: <https://github.com/markdown-it/markdown-it>
   [Ace Editor]: <http://ace.ajax.org>
   [node.js]: <http://nodejs.org>
   [Twitter Bootstrap]: <http://twitter.github.com/bootstrap/>
   [jQuery]: <http://jquery.com>
   [@tjholowaychuk]: <http://twitter.com/tjholowaychuk>
   [express]: <http://expressjs.com>
   [AngularJS]: <http://angularjs.org>
   [Gulp]: <http://gulpjs.com>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]: <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>
   [PlMe]: <https://github.com/joemccann/dillinger/tree/master/plugins/medium/README.md>
   [PlGa]: <https://github.com/RahulHP/dillinger/blob/master/plugins/googleanalytics/README.md>
