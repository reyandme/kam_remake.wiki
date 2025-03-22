# Main checklist
- check desync bug reports, to ensure there are no widespread bugs in the release anymore
- 

# Complex tasks
## Log only for gic commands not important for game state
https://trello.com/c/TfojEB7o/1645-release-ignore-game-state-wise-unimportant-commands-errors-try-catch-them-and-log-on-error
Commands like: gicGameAutoSave gicGameAutoSaveAfterPT gicGameLoadSave gicGameHotkeySet gicGameMessageLogRead

F.e. if we got an exception during autosave command execution and we clicked 'Continue', then other commands in the cycle of
TKMGameInputProcess_Multi.RunningTimer on that tick will be ignored and we will get RNG mismatch error on the very next tick. That's why we can encapsulate such commands executions into try catch to avoid rng mismatch.

Anyway we should apply it only the final RELEASE version. Since we want to catch even those errors during beta-testing process