## Game installation on Linux

___
### Foreword ###
The default steam installation will install the Steam Linux Runtime version which bundles KaM Remake stable version (r6720, dated from 10/12/2014) with `wine`.

This guide is for you if:
- this stable version couldn't work on your computer (CTD)
- or you want the latest beta release features from [Discord](https://discord.gg/UkkYceR)
- or you want to import maps or campaigns from [Knight's Tavern](https://www.knights-tavern.com/) but encounter the infamous error "Can't open the map cos it has too big  dimensions" due to Kam Remake version mismatch (old version of Kam Remake couldn't load recent maps/campaign)

This guide will use steam's proton to install KaM Remake and launch game.

Duration: 10 mins

___
### Pre-installation ###
This should be done before installation, or update game after this step is done if the game is already installed.

This step will tell steam to use a stand alone `proton` with KaM, so it shouldn't bundle neither the stable KaM Remake version nor `wine`.

1. Go to game settings:

![swappy-20230407_121822](https://user-images.githubusercontent.com/12547840/230600648-c63e9281-a7f7-4124-9a25-99cc56dbfde7.png)

2. Force steam to use proton instead, I prefer to use latest beta version of proton but you could choose a recent stable version.

![swappy-20230407_122020](https://user-images.githubusercontent.com/12547840/230600697-779a6ab1-18bc-490d-8402-3c74bfcc9c6b.png)

3. [Optional] Force proton to generate a stand-alone shell script so that you can relaunch the game from CLI, or directly get the WINEPREFIX from proton without fiddling around by adding `PROTON_DUMP_DEBUG_COMMANDS=1 %command%` to launch option in Game Settings:
![swappy-20230407_122314](https://user-images.githubusercontent.com/12547840/230602215-e111d35a-7d75-4eed-a71e-62b343d594af.png)

___
### Installation ###
1. Install KaM Or Update the game if the game is already installed before the Pre-installation step

![swappy-20230407_121247](https://user-images.githubusercontent.com/12547840/230600571-5f5746de-6f25-41c3-837b-06700231d5c3.png)

2. Then launch game at least once, so that the wine prefix folder could be generated automatically by proton (with window registry and directory structure)

3. Download KaM Remake

4. Install KaM Remake, if you do the 3rd optional step above, proton will generate a shell script file at `/tmp/proton_<user_name>/run`:
![image](https://user-images.githubusercontent.com/12547840/230603175-945fbe64-82b1-4ee9-8011-748722ce0b68.png)
You need to replace the last line to point to KaM Remake installer (replace `c:\\windows\\system32\\steam.exe "${@:-${DEF_CMD[@]}}"` with KaM Remake installer path) then run this shell script `/tmp/proton_<user_name>/run`:
![image](https://user-images.githubusercontent.com/12547840/230604324-7f4e839e-6439-4bca-940b-a4059a6b6d7a.png)



4'. Install KaM Remake, if you don't do the 3rd optional step above and want to use your own wine, you need to point your WINEPREFIX to proton wine prefix folder (compatdata folder), this prefix folder should be the same as in the generated shell script file:
```sh
WINEPREFIX="/home/<user_name>/path/to/steam/steamapps/compatdata/253900/pfx/" wine /path/to/KaM\ Remake\ Beta.exe
```
(253900 is game id of KaM in steam, as you could see in [Steam page](https://steamcommunity.com/app/253900))

5.
 
![swappy-20230407_124501](https://user-images.githubusercontent.com/12547840/230604391-82e5e8ef-ceaa-40f4-94f5-79a45bc8b417.png)

6.

![swappy-20230407_124518](https://user-images.githubusercontent.com/12547840/230604420-305f4f72-f85a-44ab-978f-4b447b692e0f.png)

7. Select the installation folder for KaM Remake, you can keep the default `C:\Program Files (x86)` which will install KaM Remake inside the proton WINEPREFIX folder, or choose the KaM installation folder @ `Z:\home\<user_name>\path\to\steam\steamapps\common\Knights and Merchants Historical Version\` (which is also choosen by KaM Steam Linux Runtim version (stable version))

![swappy-20230407_124615](https://user-images.githubusercontent.com/12547840/230604453-9cb12f88-b1af-4d1a-9b04-12107f60bdd7.png)
![swappy-20230407_124848](https://user-images.githubusercontent.com/12547840/230605020-b4f33ac4-451c-4ea0-8419-f9e309b7f6a3.png)

8. Next ... until the installation is finished.

9. [Optional] Depends on your proton/wine and/or sound quality or the annoyance with the nagging popup "OpenAL could not be initialized." Redo the 4th step above to run the OpenAL installer which is inside KaM Remake installation folder:
![image](https://user-images.githubusercontent.com/12547840/230620984-f4f1fbe2-0099-4acf-af16-701af917bc6d.png)
or
```sh
WINEPREFIX="/home/<user_name>/path/to/steam/steamapps/compatdata/253900/pfx/" wine "/full/path/to/KaM Remake Beta r15122/oalinst.exe"
```

___
### Last step: ###
![image](https://user-images.githubusercontent.com/12547840/230596944-28a73a98-0a60-4db0-8e13-726777105963.png)

Replace the launcher so that KaM Remake could be launched instead of the default executable by replacing the launch options with:
```
"/full/path/to/KaM Remake Beta r15122/KaM_Remake.exe" # %command% 
```
The `/full/path/to` depends on your choices of installation folder in last step, it is either:
- for default KaM Remake installation folder (`C:\Program Files (x86)`): the full path should be inside wine prefix folder `/home/<user_name>/path/to/steam/steamapps/compatdata/253900/pfx/drive_c/Program Files (x86)`
- for steam KaM installation folder (`Z:\home\<user_name>\path\to\steam\steamapps\common\Knights and Merchants Historical Version\`): the full path should be inside that folder (`/home/<user_name>/path/to/steam/steamapps/common/Knights and Merchants Historical Version`)

### Done ###
You could now play the game as usual!