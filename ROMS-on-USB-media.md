EmuELEC can mount your ROMS from a USB pen-drive/hdd.

NTFS formatted drive is recommended, but fat32 and ext4 should also work.

To do this just create a directory in the root of your USB media called "roms" and include a **file** (not a directory) named "emuelecroms" (no extension!) inside the roms directory.

To find the correct name of the directory of each system, please visit this link: https://github.com/EmuELEC/EmuELEC/wiki/Supported-Platforms-And--Correct-Rom-Path

for example: 

```
USB/  
   /roms
    /roms/nes
    /roms/snes
    /roms/genesis
    ...(all of your systems, etc)
    /roms/emuelecroms
```
Connect your USB and restart Emulationstation from the quit menu


Can you use "USB and SD card simultaneously" ? No, This is imposible.
you should have roms either on SD card or USB.
