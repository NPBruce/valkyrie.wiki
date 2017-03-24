Quests can contain any number of ini files will all quest data.  One of these files must be "quest.ini" and it must include the "Quest" ini section.  All other content can exist in any ini file.  All section names must be unique across all files. Unrecognised section names will be ignored.

Section types:

[[Quest|QuestIniQuest]]

[[QuestData|QuestIniQuestData]]

[[Tile|QuestIniTile]]

[[Event|QuestIniEvent]]

[[Token|QuestIniToken]]

[[Monster|QuestIniMonster]]

[[Door|QuestIniDoor]]

[[UniqueMonster|QuestIniUniqueMonster]]

[[Activation|QuestIniActivation]]

## UniqueMonster

### base

This is the monster type to use for all information not provided in the quest

### image

Path to image to use for the monster

### name

Display name for the monster

### info

Text to display for monster info.

### activation

A space separated list of monster activations, can include standard and custom activations

## Activation

### ability

Ability text for this activation.

### minion

Minion actions for this activation.

### master

Master actions for this activation.

### minionfirst

If set to true minions will always activate first.

### masterfirst

If set to true masters will always activate first.