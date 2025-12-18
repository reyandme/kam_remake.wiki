# Overview

This article is supposed to help with analyzing desynchronization bugs.
These bugs may result in:

- game crashes due to "Random check mismatch"
- replay inconsistencies, which break such replays


# Game Input Process - what makes multiplayer work well

GIP (GameInputProcess) is Remake's code, which controls game input commands (GIC) - commands sent between all players/spectators to each during a game. These are player/spectator actions, which directly influences the state of the game and must be sent to other players/spectators - ie.:

- making a building draft,
- changing ware distribution slider,
- feeding troops,
- making a beacon with b button

What is not usually supposed to be a GIC command, is anything that does not influence the game's state - ie. clicking on a building to see its menu, going to Setting menu to change your music volume, etc.

## When desynchronizations happen?

The game's randomization function (KaMRandom) entropy (randomness seed) is based on GIC commands, and not on external entropy factors, because randomized values must be synchronized between all game clients. Desynchronization is a result of randomization function reporting different results on at least two game clients. In other words, if a GIC command is not sent to all players, they get desynchronized.

### Example:
- a serf is walking from point A to point B
- at tick 100, entropy changes (due t difference in GIC commands sent to players), and game no longer gives the same random function results to all clients
- there is random influence for serf picking a new direction
- so, as a result, at some point, the serf on client A goes to the right, and serf on client B goes to the left
- at tick 120, serf in client A finds an obstacle, and changes direction (using KaMRandom function); but serf in client B keeps going straight
- the game crashes with RNG mismatch, because A tried to issue KaMRandom function 1 more time than B thinks it was supposed to

So, the actual issue happened at tick 100, but the error will show at tick 120 in release build.
This is why it is important to enable immediate failures in beta/testing builds, so such issues can be found easily on the same tick it crashed.

## Potential causes of desyncs

- A - not everything gets initialized, fields get init with different values in game or after save/load
- B - UI interactions affect the game, not everything goes through GIP
- C1 - some things may use Random instead of our deterministic gRandom
- C2 - some optional things may use our deterministic gRandom instead of Random
- D - there could be incorrect sequence of events between game and save/load (some events may be lost or repeated)
- E - some things may depend on viewport position (often thats sfx), linked with C1/C2
- F1 - some things may depend on game settings (sound off, low GFX, etc)
- F2 - some things depend on bad initialization (no sound)
- G - 8087CW discrepancies (also for different threads)
- H - multiplayer packets from disconnected players may be unevenly delivered to the remaining ones


## Mandatory requirements for checking desync issues
In normal mode (in an official release), a desync will not be caught immediately, because we do not enforce debug checks for every tick.
To ensure it is possible to debug desync issues, there is a number of things that should be enabled for debug builds (during Remake's beta cycle):

- enable RNG check network packets on every tick (as opposed to every 10 ticks)
- enable gicTempDoNothing GIP command, to ensure every tick does a GIP command
- save RNG checks into .rng file, then they can be exported through F11 menu

If they were disabled, no luck - ask project owners to reenable them for next beta build.

Also, it really helps if both players send their replays, so they can be compared against each other.

## Ideas for the future - autotests

GUI testing framework, that can simulate clicks. Check if something like Selenium exists for Delphi

Review usage of unsafe patterns in code (ie. using types of Random function, that does not synchronize between players), eliminate them, then build a testcase into the code, to ban such wrong usage somehow?

Net + game + GIP commands autotest:
- run a normal game simulation 8-12P
- ensure it has full GIP commands coverage
- use a network testing framework for Delphi (TODO find the one Rey recommended) to introduce random network delay/errors.

Add testcases for various combinations of general game settings (sound, resolution, etc.) between players

# Where to look in code

The code responsible for game's flow of events is included in

- src\game\gip\KM_GameInputProcess_Multi.pas
- src\game\KM_Game.pas
- src\net\KM_NetClientOverbyte.pas

### Desyncs automatic testing with ParallelRunner

There is a tool called ParallelRunner, used for automatically running multiple games between AI players, in order to catch most obvious desynchronization bugs.

TODO write how to compile, run it

# Troubleshooting a desynchronization issue

It can be very useful, to check which commands were ran, and in which order, for a specific player.
You need to get a replay/report from the player whose game crashed, but also from a player who was the one that had a mismatch.

TODO - how to see it in game? in logs?

## Export data

To export player command from replay, you can use:

Export data -> 

- Random checks
- GIC from rpl

Those events can also be logged (see: F11 -> Logs)

## Check both replays for which commands were issued

After exporting data, you can see what kind of commands were issued:
```
legend:
[CommandName]
tick_number random_number command_type hand_id data data data ...

[gicTempDoNothing]
 17403 1244675611 40h 03h 0 0 0 0 0 0 0 0 0 0 0 0 
[gicGameAutoSave]
 17403 0 2Fh 03h 236 81 145 120 251 195 229 64 0 0 0 0 
[gicGamePlayerChange]
 17406 0 36h 00h 3 0 0 0 0 0 0 0 0 0 0 0 
[gicGamePlayerChange]
 17406 0 36h 00h 75 105 110 103 104 116 115 32 68 122 97 112 
```
Now we need to check, what happened right before the tick mentioned on screenshot:

![](https://i.imgur.com/gMj0LTX.png)

In this example, gicGameAutoSave was the command issued on tick 17403.
So, it is likely that this command was not issued by player who had the crash report.

## Check replay inconsistency
Replay inconsistency will not crash (or does it only do that with a debug build?), so to find out the tick number, launch replay, use F11 -> "Debug Output" -> "Game tick"; then wait until the inconsistency happens.

**TODO - how to debug such replays? Usually the tick points at a gicTempDoNothing action...**