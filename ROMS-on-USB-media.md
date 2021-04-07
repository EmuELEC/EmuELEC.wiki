EmuELEC can mount your ROMS from a USB pen-drive/hdd.

NTFS formatted drive is recommended, but fat32 and ext4 should also work.

To do this just create a directory in the root of your USB media called "roms" and include a **file** (not a directory) named "emuelecroms" (no extension!) inside the roms directory.

Copy the roms you wish to the corresponding path, to find the correct name of the directory of each system, please visit this link: https://github.com/EmuELEC/EmuELEC/wiki/Supported-Platforms-And--Correct-Rom-Path

for example: 

```
USB/  
   /roms
    /roms/nes
            (nes games gohere)
    /roms/snes
            (snes games go here)
    /roms/genesis
            (genesis games go here)
    ...(rest of the systems, etc)
    /roms/emuelecroms 
```
You do not need to create all the folders you are not using. 

Connect your USB and restart Emulationstation from the quit menu

Note that is it not posible to have roms in internal and external media.

