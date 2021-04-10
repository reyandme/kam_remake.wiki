### Instructions for project compilation

#### Introduction
This instruction explains how to compile a working project.

#### Pre-requirements

 * Microsoft Windows OS: XP or higher (we did not test 95, 98, Me, 2000, but they would probably work as well)
 * Delphi (version 2009 or higher) or Lazarus (32bit, version 2.0.6 or higher). 
 * GIT client (TortoiseGit, GitHub for Windows or any other of your choice)
 * OpenGL 1.5 compliant GPU
 * Original "Knights and Merchants: The Peasants Rebellion" data files

Optional (can be ignored or skipped with conditional switches):
 * madExcept installed
 * OpenAL drivers installed

#### Walkthrough

1. Clone the project onto your PC using Git client:
   * Right-click in a folder where you want the project to be (e.g. "C:\My Documents\") and select from drop-down menu "Git Clone"
   * Specify path to our repository, `"https://github.com/reyandme/kam_remake"` and destination folder (e.g. "C:\My Documents\kam_remake\"). Git will do its job in couple of minutes.
   * From now on paths will be written as relative, so e.g. ".\Maps" means `"C:\My Documents\kam_remake\Maps"`
1. Copy resource files from your "Knights and Merchants: The Peasants Rebellion" installation.
   * You need ".\data" folder, copy whole of it into project folder. When asked - replace all of the existing files/folders.
1. You won't have our private network authentication unit, so open ".\KaM Remake.inc" file with Notepad and place a dot like so `"{.$DEFINE USESECUREAUTH}"`.
   * This will make Delphi skip all the code within `USESECUREAUTH` clauses.
   * This authentication unit makes it harder for someone to join a multiplayer game using an unofficial client that they compiled themselves.
   * If you somehow have our private network authentication unit (or you wrote your own) then you can skip this step.
1. Copy all the `*`.rx files from `".\data\gfx\res\"` to `".\SpriteResource\"` folder.
1. Use RXXPacker util to generate RXX files. This will convert sprites to the format that we use in the Remake.
   * Launch the Delphi/Lazarus and open ".\Utils\RXXPacker\RXXPacker.dpr" project.
   * Compile and launch the project.
   * Make sure all available items are selected, then press "Pack to RXX file".
   * The program will work on it silently. When it's done, all rx* files on the list will be deselected, and label above the button will change to "XXX ms".
1. If you don't have madExcept installed (it's free for non-commercial use), then open ".\KaM Remake.inc" file with Notepad and place a dot like so `"{.$DEFINE USE_MAD_EXCEPT}"`.
   * This will make Delphi skip all the code within `USE_MAD_EXCEPT` clauses.
   * If you have madExcept installed - skip this step.
   * If you want to install it check [official website](http://madshi.net/)
1. If you don't have VirtualTreeView installed, then open ".\KaM Remake.inc" file with Notepad and place a dot like so `"{.$DEFINE USE_VIRTUAL_TREEVIEW}"`.
   * This will make Delphi skip all the code within `USE_VIRTUAL_TREEVIEW` clauses.
   * If you have VirtualTreeView installed - skip this step.
   * If you want to install it check [official website](https://www.jam-software.com/virtual-treeview) and their [github repo](https://github.com/JAM-Software/Virtual-TreeView)
1. Now you can open ".\KaM Remake.groupproj" (if you have Delphi XE+) project and compile the project and/or its utility tools. Or ".\KaM Remake.dpr" if you have older Delphi version.

#### Project compilation on Lazarus details 
* Download Lazarus version 2.0.6 **32-bit** or higher with FPC (free pascal compiler) 3.2.0 or higher. Latest Lazarus version could be found at [Lazarus snapshot repository](https://sourceforge.net/projects/lazarus-snapshots/)
* Start lazarus. Open menu Package -> Online package manager. Choose BGRABitmap and install it. After package it will be unzipped and installed. Choose 'Rebuild lazarus' on request.
* Now you can open KaM_Remake.lpi and compile project