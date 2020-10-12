# Common questions and answers

## What devices does EmuELEC run on?
A: Almost any Amlogic S905, S912 (Will be removed on v4.0), S905x2, S922x/A311D and variants these include:

S905/S905x/S912/etc
* Many Android TV boxes with s905, s905x, s912, etc
* [Hardkernel Odroid C2](https://www.hardkernel.com/shop/odroid-c2/)
* [Libre Computer Le Potato](https://libre.computer/products/boards/aml-s905x-cc/)
* Some Pandora arcades (The ones that use S912) (Will be removed on v4.0)

S905x2, S905x3, S922x/A311D
* [Hardkernel Odroid N2](https://www.hardkernel.com/shop/odroid-n2-with-2gbyte-ram/) (2GB CE edition/4gb also work)
* [Khadas VIM3](https://www.khadas.com/shop-vim3)
* [Beelink Gt-King](http://www.bee-link.com/portal.php?mod=view&aid=129) / [Gt-King Pro](http://www.bee-link.com/portal.php?mod=view&aid=132)
* [Beelink GS-King X](http://www.bee-link.com/portal.php?mod=view&aid=139)
* [Beelink GT1 Mini2](http://www.bee-link.com/portal.php?mod=view&aid=123) (S905x3)
* [Hardkernel Odroid C4](https://www.hardkernel.com/shop/odroid-c4/) (S905x3)
* Other TV boxes with S905x2, S905x3 and S922x/A311D chips

EmuELEC also runs on the [Odroid Go Advance](https://www.hardkernel.com/shop/odroid-go-advance/) (v1.0 and V1.1 BE) Making it the only non-amlogic device officially supported. PLEASE NOTE: Clones of the OGA **ARE NOT SUPPORTED!** (RGB10, RK2020, RG351P, etc) as they break licenses and copyright laws. 

Although you may run into a few variants/boxes where it does not work.  
Also note that if you are purchasing a device to run EmuELEC we recommend **not** to get a S912 variant and we **HIGHLY** recommend you get a device with at least 2GB of RAM. For more details, you can also watch this [EmuELEC Buying Guide](https://www.youtube.com/watch?v=ebdoKgUdUfg).

**There are no plans to expand to other SOCS at the moment.** But there is an unofficial version of [EmuELEC-H3](https://github.com/asakous/EmuELEC-H3) for H3 devices, but we do not offer technical support for it.

## So how do I install it? 
A: Read the small guide [here](https://github.com/EmuELEC/EmuELEC/wiki/How-to-Install)

## How to use roms on an external usb device? 
A: [Here!](https://github.com/EmuELEC/EmuELEC/wiki/ROMS-on-USB-media)

## What are the supported emulators/platforms? 
A: [Here!](https://github.com/EmuELEC/EmuELEC/wiki/Supported-Platforms-And--Correct-Rom-Path) but please do respect the rompath name or your roms will not show up.

## Why doesn't game X work?
A: There may be several reasons.

The most likely one is missing or incorrect BIOS files. When trying to start a game, EmuELEC will show you what BIOS files are MISSING or UNTESTED (a version that isn't known to work correctly). This information is also available in the Menu under `Games Settings` and then `Missing BIOS`. For legal reasons, we cannot ship these files with EmuELEC and you will have to provide them yourself.

If you do not have any warning about MISSING or UNTESTED files when starting the game, something else may be going on. Most of the time, there will be logs available. Go to `Scripts / Setup` and choose `08 - send logs`. This will upload the logs and give you an URL that you can post on Discord. Without logs, we often won't be able to help.

## How to change resolution, I get black screen or my TV is not working with your image?
A: You can easily change it from the EmuELEC menu in Emulationstation. But if you have a CRT or another device that needs to be configured before booting you need to do the following: On the SD in the root of the EmuELEC partition create a file named `EE_VIDEO_MODE` and inside of it you can add your resolution, example for a CRT TV:  576cvbs  or 480cvbs, close the file, save and reboot your system, it should boot on the specified parameters.

Keep in mind that if you change from HDMI to CVBS you will have to change the input on your TV to match the one you are using, also make sure your TV actually supports the resolution.

## How to Scrape Roms
A: Answer is [here!](https://github.com/EmuELEC/EmuELEC/wiki/How-to-Scrape-Roms)

## How to Add Local Videos And Images to the roms?
A: Images and video snaps should be located at rom system folder, same name as rom file and "-image" for images, "-video" for videos, so lets take snes as example.


For image we are going to create a folder inside the rom path called images(/storage/roms/snes/images) and we insert files there, so it should be "super mario-image.jpg".

For videos we create (/storage/roms/snes/videos) and add super mario-video.mp4.
Easy isnt it?

Dont forget to enable local art from the Ui Settings and restart the emuelec after so it will load it.

## How to play OpenBOR?
A: Answer is [here!](https://github.com/EmuELEC/EmuELEC/wiki/OpenBOR)

## Bluetooth ?
A: Answer is [here!](https://github.com/EmuELEC/EmuELEC/wiki/Bluetooth)

## I have a PS3 Gamepad and it does not work, how can I make it work? 
A: Read this small guide on [using PS3 gamepads](Using-PS3-Gamepads) on EmuELEC

## I have followed the [ROMS on USB media](ROMS-on-USB-media) instructions, but my games still don't show up, how come? 
A: Some SD cards are really fast to boot and the system does not have enough time to mount the external drive, just restart emulationstation from the quit menu and if you have the correct paths the roms should now appear. 

## How to play background music?
A: Background music: .mp3 or .ogg files should go into /storage/roms/BGM after than enable the "Frontend Music" on the sound settings in the main menu.

## What is the SSH Password? 
A: SSH user is `root`  and the  SSH password is `emuelec`. You can also use software like Winscp to send ROMS to your device.

## PPSSPP standalone does not have any sound!
A: Go into the PPSSPP menu and in the audio section disable `Switch on new audio device`

## My TV is always on HDR mode, how can I turn this off?
A: If your TV has no way to turn off HDR in its settings try this:

edit the file `/storage/.config/autostart.sh` (or ConfigFiles/autostart.sh if using samba/network shares) and add this on line 10

```
echo 0 > /sys/module/am_vecm/parameters/hdr_mode
echo 1 > /sys/module/am_vecm/parameters/sdr_mode
```
reboot and HDR should be disabled, if it still doesn't work try changing 0,1 or 2 until you find the combination that works for your TV.