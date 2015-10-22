I have tried to make creating a modfile for SnakeBite as easy as possible.

To create a mod file:

1. Extract the mod you wish to install and look for the root folder
 * This will usually contain a structure of folders starting with Assets - you need to select the folder **containing** Assets, not the Assets folder itself.
2. Start makebite.exe
 * You can fill out some basic details about the mod on the left, as well as a detailed description that will be shown in the mod manager
3. Select the **root folder** (that you found before) containing your mod files
 * You will be shown the basic file structure on the right
 * If the FPK files have not been unpacked, they will be unpacked during the build
 * If they are already unpacked (using GzsTool) they will be automatically repacked during the build
4. Click "Do it (build archive)"
5. Open the selected mod file in SnakeBite

Notes to mod developers:
* You *do not* need to include any unchanged files inside each FPK, in fact it is recommended that you do not as this may cause unnecessary conflicts with other mods. SnakeBite will fetch the base FPK file when it installs your mod, before installing any files you have included.
