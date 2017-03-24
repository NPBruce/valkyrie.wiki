# Quest
The Quest section defines general quest information. Must exist in quest.ini.

## name
Name of the quest.

## description
Optional description, [[this|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used.

## type
Can be D2E or MoM.

## packs
A space separated list of expansion pack IDs.  If these are not selected this quest will not be available.

## minorperil
The threat level at which each a minor perils should be triggered.  Threat is increased by 1 each round and can be modified in events.  Minor perils are only trigged once, even if the threat passes this level more than once.

## majorperil
The threat level at which each a Major perils should be triggered.  Threat is increased by 1 each round and can be modified in events.  Major perils are only trigged once, even if the threat passes this level more than once.

## deadlyperil
The threat level at which each a Deadly perils should be triggered.  Threat is increased by 1 each round and can be modified in events.  Deadly perils are only trigged once, even if the threat passes this level more than once.

Back to [[QuestIniDetails]].