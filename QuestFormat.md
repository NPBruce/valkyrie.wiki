As a general rule quests and scanarios can be openned and resaved to update format automatically.  This page exists for developers who want to understand the changes and/or update manually (not recommended).

| Format | First Supported | Support Removed |
|--------|-----------------|-----------------|
| 4      | 1.1.0a          | -               |
| 3      | 0.9             | 1.2 (planned)   |
| 2      | 0.8.2           | 1.1             |
| 1      | 0.7             | 1.1             |
| 0      | -               | 0.9             |

# Format 4
IMPORTANT: This is unstable and likely to change
* Changed #fire var to $fire
* Added hidden to Quest
* Added UI component
* Languages now each have their own Localization file
* Allowed events to trigger new quests
* Support for symbol image type on code puzzles
* Added $restock, $%morale, $%gold, $%sellratio, $%fame, $%xp and item fame thresholds
* StartingItem renamed to QItem, added 'starting' attribute, trait pool
* QItems can be added in events
* Events can remove #shop
* Events can set music
* Added '@' var type for event triggers

# Format 3
* Button colors can now be specified (no longer automatic for pass/fail)
* Writable Valkyrie vars now start with '$'
* Added uniquehealth and uniquehealthhero to Spawn
* Added health and healthperhero to CustomMonster
* Added buttons and display to event (and event like components)
* All user facing text is now in Localization.txt
* Rename 'Item' to 'StartingItem'

# Format 2
* Audio support added
* Rename 'Monster' to 'Spawn'
* Rename 'UniqueMonster' to 'CustomMonster'
* Allow another Spawn to be used as a monster type inside a Spawn
* Add traitpool to spawn
