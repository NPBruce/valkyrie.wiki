Quests can contain any number of ini files will all quest data.  One of these files must be "quest.ini" and it must include the "Quest" ini section.  All other content can exist in any ini file.  All section names must be unique across all files. Unrecognised section names will be ignored.

Section types:

[[Quest|QuestIniQuest]]

[[QuestData|QuestIniQuestData]]

[[Tile|QuestIniTile]]

[[Event|QuestIniEvent]]

[[Token|QuestIniToken]]

## Token<Name>

Information on a token that exists on the map.  Villages, objectives and search tokens are all tokens.  Note that all tokens are hidden until revealed with an event.  Tokens have all the same data as an event, as well as:

### type

Type of token to display, default is 'TokenSearch'.  Options are from the tiles included in the content packs.

If a token has no nextevents that are not blocked by tags then the confirm button will not be displayed.

## Monster

A monster spawn event.  This has all data from an event as well as the entries below.  And {type} text found in the text body will be changed to the selected monster type name.

### monster

The monster type.  This can be a space separated list, in which case the first that is available will be used (so that expansion monsters can be listed first).

### traits

A space separated list of traits to fetch a random monster by.  If no monster types match then a monster type will be chosen randomly that matches all of the provided traits.  If this is used in combination with specific placement it is recommended to use a size trait (small, medium, huge, massive).

### placement2/placement3/placement4

A space separated list of MPlace sections.  If this is provided for the number of heros playing then the location for the Monster section will not get a marker (the camera will still move there) and instead each of the MPlate monsters will be shown.

### unique

Set to true to flag this monster as unique, which provides special info text and allows the 'defeat unique' option and event trigger.

### uniquetitle

Title to use for the unique monster info text, defaults to "Master {type}".  {type} can also manually to insert the monster type.

### uniquetext

Text to use for the unique monster info.

## MPlace

A section to define an individual monster to be placed.  Default rotation is horizontal.

### xposition

Horizontal position of the top left square (before rotation).

### yposition

Vertical position of the top left square (before rotation).

### rotation

Set to true to make monster vertical (default false).

### master

Set to true to place master rather than minion (default false).

## Door

Information on a door that exists on the map.  Note that all doors are hidden until revealed with an event.

If a token has no nextevents that are not blocked by tags then the confirm button will not be displayed.

Doors have all the same data as an event, as well as:

### rotation

Rotation in degrees of the door (0 Degrees is vertical and the default).

### color

Doors can optionally be set to a color using #RRGGBB hexadecimal notation or by standard html color names.  Default is white.

### text

This is common with event, however doors have a default text of "You can open this door with an "Open Door" action.".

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