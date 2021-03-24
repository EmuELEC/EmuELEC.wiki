Chocolate Doom is a Doom source port that accurately reproduces the experience of Doom as it was played in the 1990s.
LZDoom is a fork of GZDoom which itself is a modder-friendly source port based on the DOOM engine

# Original Games
If you just want to play single-wad/megawad games, copy those wads, iwads or pwads to "roms/ports/doom/" and you are done.
Those wads are playable with Chocolate Doom, LZDoom and prboom.

# Mods/Addons
If you want to play any mods or addons, you have to put special files with the extension ".doom" in "roms/ports/doom/".
.doom files only run with Chocolate Doom and LZDoom. If you select prboom as the default core for Doom, you will get errors!
## Format of .doom files
.doom files can contain three keywords
* GAMETYPE (can be "doom", "hexen", "heretic" or "strife" and will choose the corresponding executable. Only needed for Chocolate Doom, leave empty for LZDoom)
* SUBDIR (the directory from where chocolate-* or lzdoom is started, some mods need to be started in its own folder. Leave empty if not used)
* PARAMS (the command line parameters needed for this mod to run with chocolate-* or lzdoom)
## Examples
### Chex
For the mod/addon "Chex" you have to do these steps
* create a subfolder "roms/ports/doom-mods/chex/"
* place all files of the mod/addon into this subfolder
* create a file "roms/ports/doom/Chex 1.doom" with this content
> GAMETYPE=doom<br>
> SUBDIR=<br>
> PARAMS=-iwad /storage/roms/ports/doom-mods/chex/chex.wad -deh /storage/roms/ports/doom-mods/chex/chex.deh

After restarting emulationstation there is a new entry "Chex 1" in system doom. This works with Chocolate Doom and LZDoom.

### Strife
* create a subfolder "roms/ports/doom-mods/strife/"
* place all wads for strife into this subfolder
* create a file "roms/ports/doom-mods/Strife.doom" with this content
> GAMETYPE=strife<br>
> SUBDIR=<br>
> PARAMS=-iwad /storage/roms/ports/doom/strife/strife.wad

After restarting emulationstation there is a new entry "Strife" in system doom. This works with Chocolate Doom and LZDoom.

### Doom64 for Doom2
* create a subfolder "roms/ports/doom-mods/Doom64_for_Doom2/"
* place all wads for Doom64 for Doom2 into this subfolder
* place doom2.wad in "roms/ports/doom/"
* create a file "roms/ports/doom-mods/Doom64.doom" with this content
> GAMETYPE=doom<br>
> SUBDIR=<br>
> PARAMS=-iwad /storage/roms/ports/doom/doom2.wad -merge /storage/roms/ports/doom-mods/Doom64_for_Doom2/D64D2.wad -deh /storage/roms/ports/doom-mods/Doom64_for_Doom2/d64d2.deh

After restarting emulationstation there is a new entry "Doom64" in system doom. This works only with Chocolate Doom. According to the wiki of Chocolate Doom you have to use the option "-merge" in this case. LZDoom does not have the command line parameter "-merge". Instead you have to use the parameter "-file" there, so the file "roms/ports/doom-mods/Doom64.doom" looks like this for LZDoom:
> GAMETYPE=doom<br>
> SUBDIR=<br>
> PARAMS=-iwad /storage/roms/ports/doom/doom2.wad -file /storage/roms/ports/doom-mods/Doom64_for_Doom2/D64D2.wad -deh /storage/roms/ports/doom-mods/Doom64_for_Doom2/d64d2.deh
