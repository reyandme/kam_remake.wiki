# Overview

This article is supposed to help with analyzing desynchronization bugs.
These bugs may result in:

* game crashes due to "Random check mismatch"
* replay inconsistencies, which break such replays

It's in work-in-progress state right now, so I will keep updating it, as I understand more.

## Where to look in code

The code responsible for game's flow of events is included in

* src\game\gip\KM_GameInputProcess_Multi.pas
* src\game\KM_Game.pas
* src\net\KM_NetClientOverbyte.pas

## Desyncs automatic testing with ParallelRunner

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