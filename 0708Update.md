# Updating Quests and Scenarios to 0.8.0

There are a number of large changes to quests in 0.8.0, some of which will need manual intervention to fix when updating.

## Important!
1: There are some formatting changes.  Openning the quest and resaving will update many things (backup first!).  The old formats will still work, but in a later version of Valkyrie support will be turned off, so please update.

2: Monster selection has changed.  If traits and monster types are both provided the monster types are now used as *exclusions* rather than preferences.

3: (D2E) Peril/Threat is changed.  There are now three vars (perilMinor, perilMajor, perilDeadly) that will trigger the associated Perils.  Threat is now completely up to the quest (use var and #round).  Existing quests that are not updated with have no Perils, the threat changes in events will move to a "threat" var, but the perils won't be set.  The peril vars are set to 0 when a peril occurs (can be set back to 1 if desired).

4: Delayed events is depreciated.  Please update to using vars and #round.

5: Random numbers in event text is now depreciated, setup a var using #rand first.

## Also
1: All flags are now vars.  Resaving should do this conversion for you.  Any old flags will be renamed to have 'flag' at the start.

2: Save games now include quest data, so editing the quest and loading a game won't give you the updates.
