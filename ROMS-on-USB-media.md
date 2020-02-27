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

Note : the roms on your device will not show up on EmuELEC while your USB device is plugged in.

Also the ROMS share won't be available over the network.  To access that location over the network, you will have to browse to \\emuelec\Storage\roms2

Your USB device will be available at "\\emuelec\USB MEdia\<label_of_your_usb_device>\"

**It is recommended to set the label of your USB device to something other than "roms" when you format it to avoid any confusion between the two locations.**

