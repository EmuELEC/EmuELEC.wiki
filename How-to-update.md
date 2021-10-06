To update your EmuELEC installation: 

NOTE: Keep in mind you need at least 2GB of free space on your SD to properly update. 

* Check the releases page in https://github.com/EmuELEC/EmuELEC/releases
* Download and copy the corresponding `.tar` file as is (do not uncompress) to the update samba share (using Samba/network shares `//EMUELEC/Update` or by sftp/winscp `/storage/.update`). Using a Linux machine you can copy it directly to the `.update` directory, but it needs to be opened with root privileges. You can also copy the update file directly to the EEROMS partition `.update` folder if you prefer to use a computer. 
* Press "Start" to open the main ES menu.
* Navigate to "EmuELEC settings" -> "Danger Zone" -> "RESET EMUELEC SCRIPTS AND BINARIES TO DEFAULT" 
* The device will reboot, wait for the update to finish. 

## Remember to use the proper file for your device: 

* EmuELEC-Amlogic.aarch64-x.x.x.tar is for S905 and variants
* EmuELEC-Amlogic-ng.aarch64-x.x.x.tar is for S905x2,S922x/A311D and variants
* EmuELEC-OdroidGoAdvance.aarch64-x.x.x.tar is for the Odroid Go Advance only