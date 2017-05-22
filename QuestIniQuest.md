# Quest
The Quest section defines general quest information. Must exist in quest.ini.

## Functional
### type
Can be D2E or MoM.

### packs
A space separated list of expansion pack IDs.  If these are not selected this quest will not be available.
perils are only trigged once, even if the threat passes this level more than once.

NOTE: For Mansions of Madness do not use RN or SM, use MoM1E/CotW/FA instead.

### hidden
If set to true the quest will not be available for user selection.  Useful for second encounters, campaign stages and sub quests such as alternative layouts.

## Text
### quest.name
Name of the quest.

### quest.description
Optional description, [[this|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used.

### quest.authors (Format 5+)
Optional authors, [[this|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used.

Back to [[QuestIniDetails]].