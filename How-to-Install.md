EmuELEC **only** works on Amlogic devices, S905, S912, S905x2, S905x3, S922x, A311D.

This is a very quick and rough guide to get you started.

# How to install

1. Download the image that corresponds to your device, if there is no image for your device, try one of the generic versions
* EmuELEC-Amlogic.arm-x.x.x-generic.img.gz is for S905/S912
* EmuELEC-Amlogic-ng.arm-x.x.x-generic.img.gz is for S905x2,S905x3,S922x/A311D (notice the `ng` in the name)  

2. Use the fastest SD card you can find, it does make a difference! not all SD cards/USB drives are created equal  this will impact how fast EmuELEC loads and performs when file read/write operations are done. Then use Win32DiskImager (or a similar program, like Etcher, but be aware Etcher has been having lots of issues) to burn the image to the SD Card. 

3. Once the image is written if you are using a generic version, make sure you are using the correct DTB for your device, you can find them in the "device_trees" directory in the root of the SD card your just burned.

DO NOT USE A DTB FROM AN OLDER VERSION OR FROM ANY OTHER DISTRO!

 Example of DTB files and platforms:

* Amlogic S905 = p200/p201
* Amlogic S905X = p212
* Amlogic S905D = p230/231
* Amlogic S905W  = p281
* Amlogic S912 = q200/q201
* Amlogic S905X3 = sm1_s905x3

Note: You can find more information about the DTB that you need by running android and Terminal Emulator type: 
`cat /proc/device-tree/amlogic-dt-id` It won't give you the exact DTB but you will get enough information to figure it out. Experiment with things like RAM size (1G/2G/3G/4G) and try a _gibt variant if your box has a gigabit NIC.

You could also see if your device is listed here: https://pastebin.com/MzcGntYB

Now that you already know which file is the correct dtb for your device copy it to the root of the SD card and rename it to `dtb.img`.

4. **THIS IS A VERY IMPORTANT STEP!** Insert the SD card in your device, if this is the first time you will run EmuELEC on the device you need to press and hold the "reset" button during power on. Sometimes the reset button is hidden under the device or in the 3.5mm jack, you will need a toothpick or something similar. Press carefully until you feel a button click at the base of the 3.5mm jack while powering on the device. Pressing the reset button only has to be done once during the first boot of EmeELEC. Alternatively if your device has no reset button, you can boot into android and use an app called "Reboot to CoreELEC" (Or "[Reboot to LibreELEC](https://play.google.com/store/apps/details?id=me.thomastv.rebootupdate)") while the SD is inserted, this can also be done via terminal emulator, just type "reboot update"
5. At this point you should see the EmuELEC loading screen. If you see a black screen then try another DTB and if your device shows a recovery menu or loads into Android then check that you have written the SDcard correctly and also check that the reset button was pressed when you powered on the device. 
6. Wait for the partition expansion, the device will reboot and if there was no error you should be prompted to configure your game pad. 

NOTE: Sometimes the first boot after the partition expansion might be slow as the files are being prepared, this depends on many factors so you might not even notice it. 

# Running games

Please copy your game ROM files and media for ports such as Doom, Quake, XRick etc to the correct locations as shown in [Supported Platforms And Correct Rom Path](https://github.com/EmuELEC/EmuELEC/wiki/Supported-Platforms-And--Correct-Rom-Path). Note that ports will often require copyrighted media to function and these are not distributed with EmuELEC, you must transfer these from your own copy of the game (e.g. Doom WAD files).

# How to update

To update your EmuELEC installation just copy the corresponding .tar file to the update samba share (smb://EMUELEC/Update or by sftp/winscp /storage/.update) once the files has been copied press "Start" go into  "EmuELEC settings" -> "Danger Zone" -> "RESET EMUELEC SCRIPTS AND BINARIES TO DEFAULT" the device will reboot then wait for the update to finish.

* EmuELEC-Amlogic.arm-x.x.x.tar is for S905/S912
* EmuELEC-Amlogic-ng.arm-x.x.x.tar is for S905x2,S922x/A311D

Note: Starting with version 3.2 there are a few options to backup your settings and reset the system to default, on the EmuELEC menu (start, EmuELEC settings) inside the Danger Zone section you will find the following options:

* BACKUP EMUELEC CONFIGS  
-- This will let you backup the most important settings to the `/storage/downloads` folder (From samba/network share is "Downloads") on a file called `ee_backup_config.zip` but please note that some emulator options are not included in the backup.    

**WARNING!: Make sure you copy this file to a safe place as it will be deleted on next reboot!**

To recover your settings, just copy this file to the same path `/storage/downloads/ee_backup_config.zip` and reboot, **warning** the file will be deleted after it has been applied so make sure you have copy of it.

* RESET EMUELEC SCRIPTS AND BINARIES TO DEFAULT  
-- This will reset all of the scripts and binaries included in EmuELEC to those corresponding to the installed version, this is the option you choose if you have problems related to running the emulators, note that some of your settings will be kept.

* RESET SYSTEM TO DEFAULT CONFIG  
-- **WARNING this will completely reset all settings to default, use this option ONLY if you want a fresh start, no backup copy will be created, so make sure you create one using the "BACKUP EMUELEC CONFIGS" option first.**


# Pandora's Key 7 

If you want to install EmuELEC on Pandora's Key 7 (Amlogic S912) follow this tutorial:
http://www.emuline.org/topic/1436-tuto-modding-of-s912-based-pandora%C2%B4s-key-7-treasure-3d-and-clones/


