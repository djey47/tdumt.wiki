# installFile/uninstallFile
## Objective
This instruction allows you to replace a file in TDU directories.
## Parameters
* fileName : name of file to install.
example: FX.ini.
* fileType : optional parameter, allows to mark some files as gauges (low/high quality).
* patchDirectory : name of folder from which files to install will be taken.
example: \patchs\ini\.
* destination : name of folder to put this new file.
example: #bnkFXPath#.
here, #bnkFXPath# is a placeholder indicating location of folder : Test Drive\Euro\bnk\FX, which will
be automatically found when launching installer program. A few more placeholders can be used in
your patches and will be described later on.

## Comments
This instruction will ensure a backup of replaced files will be made before integrating new ones.
Backups will be stored in <game folder>\mods\<mod serial number>.
## Making uninstaller
Associated uninstaller can be set when using opposite instruction, which is uninstallFile. It must be
set the same way as installFile (simpler though). Uninstalling will simply take previously created
backups and put them in BNK file back.

# installPackedFile/uninstallPackedFile
## Objective
This instruction allows you to replace a file packed in a BNK.
## Parameters
* bnkFile : path and name of BNK file containing replaced file.
example : #bnkPath#\FrontEnd\HiRes\LOG_IN.bnk.
here, #bnkPath# is a placeholder indicating location of folder : Test Drive\Euro\bnk, which will be
automatically found when launching installer program. A few more placeholders can be used in your
patches and will be described later on.
* patchDirectory : name of folder from which files to integrate will be taken.
example : \patchs\screens\
* newFile : name of file to put into BNK.
example : fla_0013.2db

## Comments
This instruction will ensure a backup of replaced files will be made before integrating new ones.
Backups will be stored in <game folder>\mods\<mod serial number>.

## Making uninstaller
Associated uninstaller can be set when using opposite instruction, which is uninstallPackedFile. It
must be set the same way as installPackedFile (simpler though). Uninstalling will simply take
previously created backups and put them in BNK file back.

# updateDatabase
## Objective
This instruction allows you to change important values in encrypted database. Be careful as a wrong
operation will kill your database and send you to hell or such!
## Parameters
* resourceFileName : name of database topic to modify (Colors, CarPhysicsData, Rims, and so on…).
* resourceValues : a special value which must be built like this :
<identifier>|<your database line>
IMPORTANT thing for resourceValues, do not use ; (semicolon) to separate values. Use TAB separator
to make it compatible. You may use insert TAB feature in TDUMT's patch editor (value box).
e.g:
1243811857|1243811857<TAB>57465512<TAB>61976512<TAB>5487562<TAB>225<TAB>35<TAB>19<TAB><TAB>
35<TAB>19<TAB>2000<TAB>6<TAB>57465512<TAB>550758512<TAB>550758512<TAB>0

## Comments
2CVSUPERGT and I have made a dump of TDU Database into Excel workbooks. You should have
always them near you, as soon as you wanna use this powerful instruction 
http://dl.dropbox.com/u/182347/DL/TDU_databases_ModShop.zip
Oh and do not forget to … make frequent database backups and seriously test (better, with many
friends) your install scripts before releasing them!

## Making uninstaller
There’s no dedicated instruction for this. As the cleverest of you sure have guessed, you just have to
re-use updateDatabase but this time giving resourceValues parameter the default value.

# updateResource
## Objective
This instruction allows you to change resource used by TDU’s database. Resources are in-game
displayed values, in most of the cases. You can watch them in DB Resources (TDU Modding Tools).
## Parameters
* resourceFileName : name of database topic to modify (Colors, CarPhysicsData, Rims, and so on…).
* resourceValues : a special value which must be built like this :
<identifier1>|<your value 1>||<identifier2>|<your value 2>||…

## Comments
Please check your identifiers!
If identifier does not exist, a new resource will be added; otherwise existing resource with same
identifier will be updated.

## Making uninstaller
Again, there’s no dedicated instruction for this. Just re-use updateResource but this time giving
resourceValues parameter the default value.

# Placeholder reference (variables)
To use placeholders/variables in your instruction values, ensure to delimitate them with #...#.

| Placeholder           | ?                                            | Example                                               |
|-----------------------|----------------------------------------------|-------------------------------------------------------|
| bnkAvatarClothesPath  | Avatar clothes modelfiles folder             | …\Test DriveUnlimited\Euro\Bnk\Avatar\CLOTHES         |
| bnkFrontEndAllResPath | Folder for UI files (all quality)            | …\Test Drive Unlimited\Euro\Bnk\FrontEnd\AllRes       |
| bnkFrontEndHiResPath  | Folder for UI files (high quality)           | …\Test Drive Unlimited\Euro\Bnk\FrontEnd\HiRe         |
| bnkFXPath             | GFX configuration files                      | …\Test Drive Unlimited\Euro\Bnk\FX                    |
| bnkGaugesLowPath      | HUD files (low quality)                      | …\Test Drive Unlimited\euro\bnk\FrontEnd\LoRes\Gauges |
| bnkGaugesHighPath     | HUD files (high quality)                     | …\Test Drive Unlimited\euro\bnk\FrontEnd\HiRes\Gauges |
| bnkLevelHawaiPath     | World files                                  | …\Test Drive Unlimited\euro\bnk\Level\Hawai           |
| bnkPath               | Root folder for BNKs                         | …\Test Drive Unlimited\euro\bnk\                      |
| bnkSoundVehiclePath   | Location for engine sound files              | …\Test Drive Unlimited\euro\bnk\sound\vehicules       |
| bnkVehiclePath        | Drivable vehicle models                      | …\Test Drive Unlimited\euro\bnk\vehicules\            |
| bnkVehicleRimPath     | Drivable vehicle rims                        | …\Test Drive Unlimited\euro\bnk\vehicules\Rim\        |
| bnkVehicleTrafficPath | Traffic vehicles location                    | …\Test Drive Unlimited\euro\bnk\vehicules\traffic\    |
| dbPath                | Location for database files                  | …\Test Drive Unlimited\euro\bnk\database\             |
| desktopPath           | Current user’s desktop                       | …\Desktop                                             |
| patchPath             | Current patch (installer/uninstaller) folder | …\Desktop\My Mod installer\                           |
| tduPath               | TDU install folder                           | …\Test Drive Unlimited\                               |
| tempPath              | Temporary folder                             | Per Windows configuration                             |