# Connecting to the internet/local network

If you can it is always faster and better to use Ethernet rather than WiFi, but if you want to connect to WiFi you need to create a file called
`wifi.txt`   on the first partition of the SD (partition called EMUELEC) you could also create a file in `/storage/.config/wifi.txt` or the samba share `\\EMUELEC\configfiles\wifi.txt` but you need to be connected to the network by Ethernet first.   

Inside this file you type the name of the SSID and your password separated with a semicolon (SSID:PASSWORD)

Insert the SD to your Amlogic box and start EmuELEC once it boots up go to the "setup" (or scripts) section on Emulationstation and choose the script called "03 - WIFI", if your information on wifi.txt is correct you should now be connected to the internet and can use all the options that requires network/internet (Like scraper, ssh, etc)




