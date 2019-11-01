##There is no need to install, it runs from the sdcard

So first step is to download the latest version at https://github.com/shantigilbert/EmuELEC/releases
Select your build according to the hardware you have.

For S905X and S905W  image is EmuELEC-Amlogic.arm-3.0-Generic.img.gz

For s922 and S912 it is the NG version: EmuELEC-Amlogic-ng.arm-3.0-Generic.img.gz

Odroid and others have a separated image.

Now you have to burn the image to the sdcard, you can use Etcher or Win32 disk imager for example.
After you burn it open the folder, you will see a folder with the dtbs

##Choose the right DTB, copy it from the folder to the root of your sdcard.

SoC families:

* #Amlogic S905 = p200/p201
* #Amlogic S905X = p212
* #Amlogic S905D = p230/231
* #Amlogic S912 = q200/q201

## Rename it to dtb.img

## Plug it into your box
## Reset the box holding the reset button and then power it on with it till you see the emuelec logo

## You can also enter into Terminal Emulator apk and type reboot update then it will reboot directly to the emuelec.

Enjoy.
