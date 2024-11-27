# Building the project

Build is made using bat scripts, which are located in the `\bat\` directory.

#### Pre-requirements

* Delphi (version 2009 or higher)
* .NET Framework (version 4.0 or higher)
* GIT client (TortoiseGit, GitHub for Windows or any other of your choice)
* Inno Setup (version 6 or higher)
* Lazarus cross-platform compilation (check further instructions)
* Original "Knights and Merchants: The Peasants Rebellion" data files
* Secure assets, such as `KM_NetAuthSecure.pas` and `CheckKaM.iss`. Installation could be made without them as an unofficial release (check further instructions)
* KaM Remake video files (renamed original videos). Could be taken from any released beta version
* KaM Remake older versions, f.e. r6720

1. Clone [kam_remake](https://github.com/reyandme/kam_remake) repository to some folder on you hard drive
1. Clone [kam_remake_maps](https://github.com/reyandme/kam_remake_maps) repository to some folder on you hard drive
1. Clone `ScriptingEditor` repository to some folder on you hard drive, if you have access to it. Otherwise skip this step
1. Clone `kam_remake_private` repository to some folder on you hard drive, if you have access to it. Otherwise skip this step
1. fpcupdeluxe installation.
fpcupdeluxe is used to configure FPC compiler and Lazarus to compile linux dedicated servers.<br>
[fpcupdeluxe web site](https://wiki.freepascal.org/fpcupdeluxe)<br>
[fpcupdeluxe github repo](https://github.com/LongDirtyAnimAlf/fpcupdeluxe/releases)<br>
* Download and run latest fpcupdeluxe version (tested on the version v2.4.0e)
* Choose directory to install fcupdeluxe. 
* On the `Basic` tab choose `Install/update FPC + Lazarus`. Tested on FPC v3.2.0, Lazarus v3.4. Neccesary packes will be downloaded and insalled into the chosen folder.
* On the `Cross` tab choose CPU `i386` and OS `linux` and click `Install compiler` to install linux x86 compiler
* On the `Cross` tab choose CPU `x86_64` and OS `linux` and click `Install compiler` to install linux x64 compiler
1. Create file `\bat\rsvars_local.bat` in the project directory and set variables in it:

```
@REM Variable which ensures this script (rsvars_local.bat) was called
@SET LOCAL_VARS_SCRIPT_LOADED=True       

@REM Path to your Delphi or RAD studio installation
@SET BDS_LOCAL=C:\Program Files (x86)\Embarcadero\Studio\20.0

@REM Path to your Delphi or RAD studio common dir
@SET BDSCOMMONDIR_LOCAL=C:\Users\Public\Documents\Embarcadero\Studio\20.0

@REM Path to Microsoft .NET Framework 
@SET FrameworkDir_LOCAL=C:\Windows\Microsoft.NET\Framework\v4.0.30319

@REM Microsoft .NET Framework version
@SET FrameworkVersion_LOCAL=v4.0

@REM Microsoft .NET Framework version SDK Dir (not used atm)
@SET FrameworkSDKDir_LOCAL=

@REM Path to Inno Setup installation
@SET ISC_DIR_LOCAL=C:\Program Files (x86)\Inno Setup 6

@REM Path to Lazarus cross-platform installation for Linux
@SET LAZARUS_LINUX_LOCAL=C:\fpcupdeluxe_3.0.0_1.8.0\lazarus

@REM Path to cloned kam_remake_maps repository
@SET KMRMapsRepoDir_LOCAL=C:\Repositories\kam_remake_maps

@REM Path to cloned kam_remake_private repository, if existing
@SET KMRPrivateRepoDir_LOCAL=C:\Repositories\kam_remake_private

@REM Path to cloned ScriptingEditor repository
@SET ScriptingEditorDir_LOCAL=C:\Repositories\ScriptingEditor

@REM Path to KMR older version, f.e. r6720 or other Beta version
@SET KMRPrevVersionDir_LOCAL=С:\Games\KaM Remake r6720

@REM RXA sprites dir. Previous Beta version could be used
@SET SpritesRXADir_LOCAL=D:\Games\KaM Remake Beta r15122\data\Sprites

@REM Directory to ScriptingEditor folder
@SET ScriptingEditorDir_LOCAL=D:\Development\Delphi\Repos\ScriptingEditor

@REM Path to Knights and Merchants The Peasants Rebellion
@SET KaMOrigDir_LOCAL=C:\Games\KaM The Peasants Rebellion

@REM Path to the folder, where new build will be made
@SET BuildFullDir_LOCAL=C:\KaM_Remake Beta
```


7. To build installation exe file you will need to run `\bat\make_beta_and_installer.bat` (in your `kam_remake` repository). It could take up to 5-10 minutes. At the end there should be a message that InnoSetup Compilation is complete. 
If you do not receive this message, it means the installation have failed. You will see what was the last step and check details in the corresponding log file.