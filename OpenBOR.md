OpenBOR only works with .pak files, if you have an extracted game you will need to create a .pak first.  

There is a file called master.cfg in /storage/.config/openbor, it comes pre-configured for a USB game pad (in this case Logitech F310) and it might work for your game pad. But if sound is weird or game-pad is not working, you will need to use a keyboard to set your game pad.  

After you set up your game, copy the resulting file from /storage/.config/openbor/Saves/{gamename}.cfg file to /storage/.config/openbor/master.cfg this will now be the master.cfg file that will be used with new games you play (it only gets copied once per game)


