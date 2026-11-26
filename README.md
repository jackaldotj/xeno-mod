XENO MOD for Species: Unknown, version 1.3

There are two ways to install the mod. Pick one:
  PART 1  Install by hand: copy two folders into the game. No scripts needed.
  PART 2  Install with the optional installer: a separate "Installer scripts" download on the
          mod page that does Part 1 for you.
Either way, everyone in the group needs the mod installed, including the host, and everyone
needs the same version (and the same download: normal or Always-Xeno).


=============================================================================================
PART 1: INSTALL BY HAND
=============================================================================================

INSTALL
1. Close Species: Unknown.
2. Open the game folder: in Steam, right-click Species: Unknown > Manage > Browse local files.
   Then open the "SpeciesUnknown" folder inside it (the one that has "Binaries" and "Content").
3. Unzip this download and open its "files" folder. Copy the two folders in it, "Binaries"
   and "Content", into that SpeciesUnknown folder. If Windows asks, choose to replace the files.
4. Play through Steam as usual.

IF YOU ALREADY USE UE4SS FOR OTHER MODS
Copy everything except files\Binaries\Win64\ue4ss\Mods\mods.txt, so your own mod list stays.
Then open your ...\Binaries\Win64\ue4ss\Mods\mods.txt in Notepad and add this line at the top:
    XenoSpawner : 1
You can also skip dwmapi.dll, UE4SS.dll and UE4SS-settings.ini to keep your own UE4SS, but the
mod is made and tested on the UE4SS build listed at the bottom; v3.0.1 and older may not run it.

UNINSTALL
In the SpeciesUnknown game folder, delete:
  Binaries\Win64\ue4ss\Mods\XenoSpawner\                (the whole folder)
  Content\Paks\~mods\pakchunk100-Windows_P.pak, .ucas and .utoc
and remove the "XenoSpawner : 1" line from Binaries\Win64\ue4ss\Mods\mods.txt.
If no other mod uses UE4SS, also delete Binaries\Win64\dwmapi.dll and the Binaries\Win64\ue4ss\
folder. That puts the game back exactly as it was.

UPDATE TO A NEW VERSION
1. Close Species: Unknown.
2. Copy the new version's "Binaries" and "Content" folders over the old ones, replacing the
   files. (Or uninstall first as above, then install the new version, for a fully clean start.)
3. Delete the old Xeno mod zip and any old XenoMod folder so they don't get mixed up.


=============================================================================================
PART 2: INSTALL WITH THE OPTIONAL INSTALLER
=============================================================================================

The installer is a separate, optional download on the mod page ("Installer scripts"). It holds
"Install Xeno Mod.bat" and "Uninstall Xeno Mod.bat" and works with both mod downloads, normal and
Always-Xeno. Both files are plain text: open them in Notepad to read exactly what they do.
It is kept separate so this download holds only the mod files.

INSTALL
1. Close Species: Unknown.
2. Download this mod file AND the installer file. Leave this mod zip in your Downloads folder or
   on your Desktop (zipped or unzipped, either works).
3. Unzip the installer download and double-click "Install Xeno Mod.bat".
   (If Windows shows "Windows protected your PC", click "More info", then "Run anyway".)
4. It finds the game and this mod download by itself, shows exactly what it will add, and asks
   before changing anything. Type Y to go ahead. If it can't find the game, it asks you to pick
   the game folder.
   If you already use UE4SS, it asks first: K keeps your UE4SS as it is, R uses the one that
   comes with the mod (yours is backed up and the uninstaller puts it back).
5. Wait for "Done!", press any key, then play through Steam as usual.

IF YOU HAVE BOTH THE NORMAL AND THE ALWAYS-XENO DOWNLOAD
The installer uses the highest version it finds and tells you which one it picked. To choose
yourself, unzip the mod download you want, put the two .bat files inside its folder (next to
its "files" folder) and run "Install Xeno Mod.bat" from there. Whatever sits next to the
installer is always used first.

UNINSTALL
Close the game, double-click "Uninstall Xeno Mod.bat" and type Y. It removes the Xeno files and
puts back any UE4SS files the installer backed up. It removes UE4SS only if the Xeno installer
put it there and no other UE4SS mods use it. (If you installed by hand with Part 1, it removes
the Xeno files but leaves UE4SS; delete that by hand as Part 1 explains.)

UPDATE TO A NEW VERSION
1. Close Species: Unknown.
2. Double-click "Uninstall Xeno Mod.bat" and type Y.
3. Delete the old Xeno mod zip and any old XenoMod folder from Downloads, Desktop and
   Documents, including copies like "XenoMod (1).zip".
4. Download the new version (and the newest installer file) and double-click
   "Install Xeno Mod.bat" again.


=============================================================================================
WHAT GETS INSTALLED
=============================================================================================
All inside the game folder, ...\steamapps\common\Species Unknown\SpeciesUnknown:
  Binaries\Win64\dwmapi.dll                UE4SS loader, which starts UE4SS with the game
  Binaries\Win64\ue4ss\                    UE4SS, the open-source mod loader the mod runs on: a
                                           development build of 9 Oct 2026 (a v4.0.0 pre-release,
                                           newer than v3.0.1; MIT licence,
                                           https://github.com/UE4SS-RE/RE-UE4SS)
  Binaries\Win64\ue4ss\Mods\XenoSpawner\   the Xeno mod script (plain-text Lua, readable in Notepad)
  Content\Paks\~mods\pakchunk100-Windows_P.pak/.ucas/.utoc   the Xeno model, animations, sounds
The installer (Part 2) also writes one small note, Binaries\Win64\ue4ss\XenoMod-installed.txt,
so the uninstaller knows what to remove.
Nothing is written to the registry or outside the game folder, nothing runs at startup,
no admin rights are needed, and the mod opens no internet connections of its own (co-op uses the
game's own networking). Some antivirus tools warn about dwmapi.dll: it is how UE4SS gets loaded into the game, and every UE4SS mod works this way. You can compare it with the official UE4SS release.
