Bezels only work for emulators that use Libretro/Retroarch. 

Enable bezels, on the main menu select:

```
EmuELEC
--- Enable RA bezels
```
Next time you run a game that uses Libretro/Retroarch you will see a default bezel.

You can also download (you need to be connected to the internet) some bezels from the main menu:

```
System Settings
-- Update & Downloads
---- The Bezel Project
------ Install Bezels
```
Select the platform you would like to install bezels for and wait until they download and install.

IMPORTANT NOTE: The bezels will compare the name to your current ROM, if the names do not match no bezel will be installed, names are based on No-intro.

If you would like to manually install bezels or splash screens you can do it by using the `Bezels` or `Splash` network share (samba, or if using winscp/ssh in `/storage/roms/bezels` and `/storage/roms/splash`) create a folder for the platform you would like to use (e.g /storage/roms/bezels/nes) and place your bezels in there, default.cfg is for the default bezel for that system (e.g `/storage/roms/bezels/nes/default.cfg`), and rom names also apply here, only .cfg and .png files

