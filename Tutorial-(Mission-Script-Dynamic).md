# Dynamic Mission Script Tutorial
This is a quick guide to help you get started with dynamic scripts.

## Tools

### Notepad++

First you need a nice environment to edit your scripts. We don't have a fancy IDE (yet), but Notepad++ is a nice text editor with syntax highlighting that I'd highly recommend:

http://notepad-plus-plus.org/

To set it up to automatically syntax highlight KaM Remake script files:
 * Click Settings -> Style Configurator
 * From the language list, select Pascal
 * In "User ext." enter script<br/>
Here's a screenshot of the Style Configurator after it's been setup correctly:
![image](http://i.imgur.com/b9ux7TA.png)

Now when you open scripts they should be nice and colourful with syntax highlighting, which makes editing easier.

You could also add autocomplete plugin for Notepad++, provided by @Strangelove. It can be really useful to remind procedures names or its descriptions.
Here it is screenshots with examples of how it works: <br />
![example1](http://i.imgur.com/OwBJeKm.png)<br />
![example2](http://i.imgur.com/NDjpyVZ.png)

To install autocomplete plugin for Notepad++ follow next steps:
* download plugin file `pascal.xml` from the next [link](https://github.com/reyandme/kam_remake/blob/master/Docs/ScriptingPlugins/Notepad%2B%2B/pascal.xml)<br />
![pascal.xml](https://i.imgur.com/vDmeLId.png)
* copy it into `autoCompletion` folder inside your Notepad++ installation folder. For Windows users default Notepad++ directory is `C:\Program Files (x86)\Notepad++`, so you need to copy `pascal.xml` into `C:\Program Files (x86)\Notepad++\autoCompletion` in that case. For some old version of Notepad++ you may try `C:\Program Files (x86)\Notepad++\plugins\APIs` folder instead.
* make sure you choose Pascal language in the Notepad++ while editing script
* Done!

Also you can setup script validating by ScriptValidator.exe (comes with KaMRemake distributive) from Notepad++:
* open script to validate (script should be saved on disk, you can't validate newly created script)
* press F5 to open 'Run' menu
* select ScriptValidator.exe on your computer
* add to the ScriptValidator.exe path next string: `"$(FULL_CURRENT_PATH)"`, so path altogether looks like
```
"C:\path to script validator\ScriptValidator.exe" "$(FULL_CURRENT_PATH)"
```
Check trailing double-quotes for both path and "$(FULL_CURRENT_PATH)". They are important in case path to script validator or to script file contain spaces.
* optionally 'Save' this run command and set it on some hotkey, f.e. F9
* press 'Run'
* Script validator window opens with ready validation result!

### VS Code

There is also autocomplete plugin for Visual Studio Code users, provided by @RandomLyrics.
[Usage example](https://i.imgur.com/NNsmoF3.gif)
Installation instructions:
* Download snippet file from the next [link](https://github.com/reyandme/kam_remake/blob/master/Docs/ScriptingPlugins/VisualStudio/VSCodeKamRemakeSnippets.txt)
* Install Visual Studio Code (its free https://code.visualstudio.com/)
* Open VSCode
* Install Extension OmniPascal (Gives colors and helps with class references(intelisense))
[Window screenshot](https://i.imgur.com/2K8R449.png)
* Open Folder with your script
[Open folder dialog screenshot](https://i.imgur.com/COJ6uqw.png)
* Press Ctrl + Shift + P
* Type "Open User Settings"
* Copy this like on screenshot below:
```
"files.associations": {
        "*.script": "objectpascal"
    }
```
[screenshot](https://i.imgur.com/4N0z6Ys.png)
* Press Ctrl + S
* Press Ctrl + Shift + P
* Type "Open User Snippets"
* Type "ObjectPascal"
* Replace all text from opened file with text from previously downloaded file `VSCodeKamRemakeSnippets.txt`
* Press Ctrl + S
* Done. Try typing snippets in your script like presented on .gif above :)

You should also know how to use the Script Validator. Run ScriptValidator.exe from the main KaM Remake folder. Browse to a script file and click validate. It will show you any warnings/errors about the script, which saves you from restarting the mission just to check for minor errors in the script.

## Writing

Next, lets write your first script!
 * Make a new map in the KaM Remake editor, give player 1 a storehouse, some supplies and serfs/labourers, and save it in singleplayer as "Hello World".
 * Then browse to "Maps\Hello World" in your KaM Remake folder, which is where ever you have the KaM Remake installed (possibly C:\KaM Remake or C:\Program Files\KaM Remake)
 * Make a new file in Notepad++ and save it in that folder as "Hello World.script".
 * Put this into the file:
```pascal
procedure OnTick;
begin
  if States.GameTime = 10 then
    Actions.ShowMsg(0, 'Hello World');
end;
```
 * Save the script file and run the mission from the singleplayer maps menu.

If you did it correctly you should get a message after 1 second saying "Hello World". Well done, you've made your first script! Now I'll explain what is going on in that script:

First open up our wiki page for dynamic scripts:

https://github.com/reyandme/kam_remake/wiki/MissionScriptsDynamic

This is a complete reference guide for all the commands we have implemented in the scripts. There are three main elements:
 * Events - If you have declared these procedures in your script the game will call them when certain events happen. They are the entry point for the game to run something within your script, there's no other way.
 * States - These allow you to query the game (without changing it). For example States.!GameTime gives you the current game time.
 * Actions - These allow you to change the game in some way. For example Actions.!ShowMsg displays a message to the player.

This page is also useful:

https://github.com/reyandme/kam_remake/wiki/MissionScriptsLookups

It has lookup tables for house, unit and ware types.

Now I'll explain each line of the code:

 * _procedure !OnTick;_  - This is a procedure to handler an event which the game will run when a certain event occurs. In this case, the event is "Tick", which you can see from the wiki page occurs every time the game updates (10 times per second). So your procedure "!OnTick" will be executed 10 times per second by the game each time it updates everything.
 * _if States.!GameTime = 10 then_ - This line queries the game to get the current game time, measured in ticks (10 ticks per second). If that time is equal to 10, the statement after this line will be executed.
 * _Actions.!ShowMsg(0, 'Hello World');_ - This line sends a message to player 0 (player 1 in the map editor, script players are zero based) with the text "Hello World".

Now lets try some more complicated expressions. Lets show a message every 30 seconds if the player has a school or an inn, but does not have a stonemason. Here is the code that would do that:
```pascal
procedure OnTick;
begin
  if (States.GameTime mod 300 = 0) 
  and ((States.StatHouseTypeCount(0, 13) > 0) or (States.StatHouseTypeCount(0, 27) > 0)) 
  and not (States.StatHouseTypeCount(0, 14) > 0) then
    Actions.ShowMsg(0, 'You should built a stonemason');
end;
```
 * From the lookup tables page (linked above) you can see what the house indexes mean, 13 is school, 27 is inn and 14 is stonemason.
 * Lookup !StatHouseTypeCount on the wiki page and make sure you understand what the two parameters are. The boolean logic (and/or/not) in the statement above should be fairly obvious. 
 * The operator "mod" gives the remainder from division, so in this case we divide the game time by 300 (30 seconds) and take the remainder. This remainder will cycle from 0 to 299 every 30 seconds, so if we check when it is equal to 0 the statement will be true once every 30 seconds.

Now lets do something more complicated. At the start of the mission we will give the player a group of 9 knights at 10;10 (X;Y). When the player builds a school we will order those knights to move to 20;20. Each time the player builds a house the script will congratulate him, and tell him if the knights were moved.
Here is the script:
```pascal
var Knights: Integer;

procedure OnMissionStart;
begin
  Knights := Actions.GiveGroup(0, 22, 10, 10, 0, 9, 3);
end;

procedure OnHouseBuilt(aHouseID: Integer);
var MyText: AnsiString;
begin
  if States.HouseOwner(aHouseID) <> 0 then
    Exit;

  MyText := 'You finished a house! Good job!';
  if (States.HouseType(aHouseID) = 13) then
  begin
    Actions.GroupOrderWalk(Knights, 20, 20, 0);
    MyText := MyText + '|Knights were ordered to walk!';
  end;

  Actions.ShowMsg(0, MyText);
end;
```
 * Firstly, at the top of the script we are declaring a global variable. A variable is used to store something for later, in this case we store a pointer to the group of knights (a Group ID), which is stored as an Integer (number).
 * We use the event !OnMissionStart to add the knights to the game and remember their ID (pointer) for later, in the variable called "Knights".
 * 22 is the unit index for knights (you can see that in the lookup page)
 * 0 is used for the facing direction of the knights, which means north (you can see that in the lookup page)
 * When a house is built, we check we do nothing if the house is not owned by player 0. If it is, we check if the house is a school and if so, order the knights to move
 * <> means "not equal to" in Pascal
 * Exit leaves the procedure immediately without running any lines below it
 * We create a local variable (only accessible within this procedure) called MyText to store a string (text) and add to it throughout the procedure, then display that string to the player at the end
 * Vertical bar (|) is used in text to create a new line in KaM text messages


For more examples take a look at some of the scripted missions included in the Remake. For example the "special" multiplayer maps have more complicated scripts which you can learn from.

I hope you enjoyed this quick tutorial, please let us know if you find any parts of it confusing so we can improve it.

Thanks for reading, happy scripting!


## Resources
 * *Lookup tables* (unit/house/ware types): [Mission Scripts Lookups](https://github.com/reyandme/kam_remake/wiki/Lookup-Tables-(Mission-Script-Dynamic))
 * *Scripting reference*: [Mission Scripts Dynamic](https://github.com/reyandme/kam_remake/wiki/MissionScriptsDynamic)
 * *Language reference*: [Delphi basics](http://www.delphibasics.co.uk/) - our scripts don't have all the features of Delphi, but this is still a useful reference

Special thanks to @**Strangelove** and @**RandomLyrics** for script autocomplete plugins.