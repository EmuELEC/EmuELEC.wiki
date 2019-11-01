# V3.0 and up
Open the main menu, "Network Settings" and enable WiFi then enter your WiFi SSID and KEY (Password), after you select "Back" it should connect to your network.

Alternative you can open the file `/emuelec/configs/emuelec.conf` (or configfiles/emuelec/configs/emuelec.conf on samba share) and enter your information manually in the `B - Network` section, you will connect to WiFi after reboot.


# Prior to v3.0
If you can it is always faster and better to use Ethernet rather than WiFi, but if you want to connect to WiFi you need to create a file called
`wifi.txt`   on the first partition of the SD (partition called EMUELEC) you could also create a file in `/storage/.config/wifi.txt` or the samba share `\\EMUELEC\configfiles\wifi.txt` but you need to be connected to the network by Ethernet first.   

Inside this file you type the name of the SSID and your password separated with a semicolon (SSID:PASSWORD)

Insert the SD to your Amlogic box and start EmuELEC once it boots up go to the "setup" (or scripts) section on Emulationstation and choose the script called "03 - WIFI", if your information on wifi.txt is correct you should now be connected to the internet and can use all the options that requires network/internet (Like scraper, ssh, etc)




