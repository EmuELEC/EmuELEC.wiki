# Chocolate Doom
Chocolate Doom is a Doom source port that accurately reproduces the experience of Doom as it was played in the 1990s.

# Original Games
If you just want to play single-wad games, copy those wads, iwads or pwads to "roms/ports/doom/" and youa re done.
Those wads are playable with Chocolate Doom and prboom.

# Mods/Addons
If you want to play any mods or addons, you have to put special files with the extension ".choco" in "roms/ports/doom/".
.choco files only run with Chocolate Doom. If you select prboom as the default core for Doom, you will get errors!
## Format of .choco files
.choco files can contain three keywords
* GAMETYPE (can be "doom", "hexen", "heretic" or "strife" and will choose the corresponding executable)
* SUBDIR (the directory from where chocolate-* is started, some mods need to be started in its own folder. Leave empty if not used)
* PARAMS (the command line parameters needed for this mod to run with chocolate-*)
## Examples
### Chex
For the mod/addon "Chex" you have to do these steps
* create a subfolder "roms/ports/doom-mods/chex/"
* place all files of the mod/addon into this subfolder
* create a file "roms/ports/doom/Chex 1.choco" with this content
> GAMETYPE=doom<br>
> SUBDIR=<br>
> PARAMS=-iwad /storage/roms/ports/doom-mods/chex/chex.wad -deh /storage/roms/ports/doom-mods/chex/chex.deh

After restarting emulationstation there is a new entry "Chex 1" in system doom

### Strife
* create a subfolder "roms/ports/doom-mods/strife/"
* place all wads for strife into this subfolder
* create a file "roms/ports/doom-mods/Strife.choco" with this content
> GAMETYPE=strife<br>
> SUBDIR=<br>
> PARAMS=-iwad /storage/roms/ports/doom/strife/strife.wad

After restarting emulationstation there is a new entry "Strife" in system doom

### Doom64 for Doom2
* create a subfolder "roms/ports/doom-mods/Doom64_for_Doom2/"
* place all wads for Doom64 for Doom2 into this subfolder
* place doom2.wad in "roms/ports/doom/"
* create a file "roms/ports/doom-mods/Doom64.choco" with this content
> GAMETYPE=doom<br>
> SUBDIR=<br>
> PARAMS=-iwad /storage/roms/ports/doom/doom2.wad -merge /storage/roms/ports/doom-mods/Doom64_for_Doom2/D64D2.wad -deh /storage/roms/ports/doom-mods/Doom64_for_Doom2/d64d2.deh

After restarting emulationstation there is a new entry "Doom64" in system doom
