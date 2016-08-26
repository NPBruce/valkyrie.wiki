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



