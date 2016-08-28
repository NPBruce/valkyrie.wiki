This guide will detail how to create a Descent Quest for Valkyrie.

# data location

Quest data is stored in %AppData%/Roaming/Valkyrie/Quests.

Quests can either be individual file(s) in their own directory or they can be included in a Valkyrie package file.  After running Valkyrie an example package file will be created at this location.

# Package Files

Package Files are zip files with a .valkyrie extension that contain one or more quests. To extract rename to .zip and use a zip extractor. To create zip one or more quests and rename the file to have a .valkyrie extension.

# quest.ini

All quests must have a quest.ini file.  This is in ini format and identifies the quest.

# ini Sections
ini sections can exist in any included ini file (other than those that must be in quest.ini), multiple files are used for convenience only. All section names must be unique. Unrecognised section names will be ignored.

## Quest

Defines general quest information. Must exist in quest.ini

### name
Name of the quest.

### description
Optional description.

## QuestData
An optional list of ini files that are to be included in the quest.

## Tile<Name>

Information on a tile that is part of the map.  Transitions, extensions, caps and entrances are all tiles.  Note that all tiles are hidden until revealed with an event.

### side

The tile side name to use.  This must match the names from the content packs.

### xposition

The horizontal position in squares of the left most square on the tile (before rotation)

### yposition

The vertical position in squares of the top most square on the tile (before rotation)

### rotation

rotation angle in degrees around the top left corner of the tile.


## Token<Name>

Information on a token that exists on the map.  Villages, objectives and search tokens are all tokens.  Note that all tokens are hidden until revealed with an event.

### type

Type of token to display, default is 'Search-Token'.  Options are:

* Search-Token
* Objective-Token-Black (this is the question mark)
* Objective-Token-Green

### xposition

The horizontal position in squares of the token.

### yposition

The vertical position in squares of the token.

### text

The text to be displayed when this token is selected.

### event

The event to call if the dialogue is confirmed or passed (optional).

### failevent

Optional setting for pass/fail dialogue. If set the confirm button is replaced with a pass button and a fail button is added which will trigger this event.

### maxhero

Maximum number of Heroes that can be selected during this event.  Set to 0 to disable selection (default).

### minhero

The minimum number of Heroes required to be selected during this event.

### hero

The event name in which Heroes were selected to highlight during this event.  If maxhero is also set this selection can be changed.

