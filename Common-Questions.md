# Common questions and answers

## How to install ? [Here!](https://github.com/shantigilbert/EmuELEC/wiki/How-to-Install)

## How to use roms on an external usb device? 
A: [Here!](https://github.com/shantigilbert/EmuELEC/wiki/ROMS-on-USB-media)

## What are the supported emualtors/platforms? 
A: [Here!](https://github.com/shantigilbert/EmuELEC/wiki/Supported-Platforms-And--Correct-Rom-Path) but please do respect the rompath name or your roms will not show up.

## How to change resolution, I get black screen or my TV is not working with your image?
A: You can easily change it from the EmuELEC menu in Emulationstation. But if you have a CRT or another device that needs to be configured before booting you need to do the following: On the SD in the root of the EmuELEC partition create a file named `EE_VIDEO_MODE` and inside of it you can add your resolution, example for a CRT TV:  576cvbs  or 480cvbs, close the file, save and reboot your system, it should boot on the specified parameters.

## How to Scrape Roms
A: Answer is [here!](https://github.com/shantigilbert/EmuELEC/wiki/How-to-Scrape-Roms)

## How to Add Local Videos And Images to the roms?
A: Images and video snaps should be located at rom system folder, same name as rom file and "-image" for images, "-video" for videos, so lets take snes as example.


For image we are going to create a folder inside the rom path calles images(/storage/roms/snes/images) and we insert files there, so it should be "super mario-image.jpg".

For videos we create (/storage/roms/snes/videos) and add super mario-video.mp4.
Easy isnt it?

Dont forget to enable local art from the Ui Settings and restart the emuelec after so it will load it.

## How to play OpenBOR?
A: Answer is [here!](https://github.com/shantigilbert/EmuELEC/wiki/OpenBOR)

## Bluetooth ?
A: Answer is [here!](https://github.com/shantigilbert/EmuELEC/wiki/Bluetooth)

## I have followed the [ROMS on USB media](ROMS-on-USB-media) instructions, but my games still don't show up, how come? 
A: Some SD cards are really fast to boot and the system did't had enough time to mount the external drive, just restart emulationstation from the quit menu and if you have the correct paths the roms should now appear. 

## How to play background music?
A: Background music: .mp3 or .ogg files should go into /storage/roms/BGM after than enable the "Frontend Music" on the sound settings in the main menu.

## What is the SSH Password? 
A: SSH user is `root`  and the  SSH password is `emuelec`. You can also use software like Winscp to send ROMS to your device.

## PPSSPP standalone does not have any sound!
A: Go into the PPSSPP menu and in the audio section disable `Switch on new audio device`