### If you don't own a Dolphin Bar, you can now connect and use your wiimote with a normal IR sensorbar (or even candle light) in retroarch.

Here are the necessary steps:

1. Boot up EmuELEC 4.8

2. Go directly to EMUELEC SETTINGS --> GAMEPAD CONFIG --> CONNECT WIIMOTE(S)

3. Put your Wiimote in pairing mode and press OK, the system will scan for the Wiimote. The best way is to press the red pairing button under the batteries on the back of the Wiimote. You can also press and HOLD the 1+2 buttons. If the LEDs stop blinking while scanning, hold them again until the wiimote is found. This can take multiple tries, be patient. In the end, a window will pop up: Wiimote successfully connected. Press okay. Do not configure the Wiimote with the controller configuration inside ES.

4. Assign P2'S CONTROLLER in "CONTROLLER AND BLUETOOTH SETTINGS" to NINTENDO WII REMOTE

5. Power on your sensor bar (must be situated on top on your TV) or light the candle

6. Go to EMUELEC SETTINGS --> GAMEPAD CONFIG --> ACTIVATE WIIMOTE WITH IR SENSORBAR. If it is activated, it will create a background process that is creates a virtual mouse called "Wiimote IR"

### Using the wiimote as a lightgun in retroarch (Example: BATTLE CLASH for SNES)

1. Start the game. If you have assigned your Wiimote in the ES menu, Retroarch will recognize it (in port 2, for example)

2. Go into the retroarch menu --> QUICK MENU --> CORE OPTIONS. Enable "Show Light Gun Settings"

3. Go to INPUT  --> RetroPad Binds --> Port 2 Controls.  Device index will show "Nintendo Wii Remote", Mouse Index must be "Wiimote IR"

3. Go into QUICK MENU --> CONTROLS. Choose Port 2 Controls (if you have the Wiimote set as P2 controller before in ES)

4. Change "DEVICE TYPE" to "Super Scope"

5. Resume game. There will now be a crosshair on screen and your Wiimote will act as a light gun.

6. Happy shooting!