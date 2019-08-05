# Quest
The Quest section defines general quest information. Must exist in quest.ini.

## Functional
### format
See: [[QuestFormat]]

### type
Can be D2E or MoM.

### packs
A space separated list of expansion pack IDs.  If these are not selected this quest will not be available.
perils are only trigged once, even if the threat passes this level more than once.

NOTE: For Mansions of Madness do not use RN or SM, use MoM1E/CotW/FA instead.

### hidden
If set to true the quest will not be available for user selection.  Useful for second encounters, campaign stages and sub quests such as alternative layouts.

### defaultlanguage
The default language file. Missing keys from non default language files will be resolved from this file.

See also: [[QuestIniQuestText]], [[Translations]].

### image (Format 5+)
Optional relative path to a jpeg or PNG file to display on quest selection.  Will be displayed at 1:1 aspect.

### difficulty (Format 5+)
Optional quest difficulty from 0 (easiest) to 1 (hardest).  If provided and not 0 will add a difficulty display to quest selection.

### minhero (Format 5+)
Optional minimum hero count for quest, defaults to 2.

### maxhero (Format 5+)
Optional maximum hero count for quest.  Defaults to 4 for D2E and 5 for MoM.

Maximum of 4 for D2E and 5/10 (format 7+) for MoM.

### lengthmin (Format 5+)
Optional quest duration to show on quest selection.

### lengthmax (Format 5+)
Optional quest duration to show on quest selection.

### version (Format 11+)
Unique string identifier, if different to version on remote listing will prompt user for available update.

### languages_name.<lang> (Format 11+)
The name of the quest in the associated language.

### languages_synopsys.<lang> (Format 11+)
The synopsys of the quest in the associated language.

### languages_authors_short.<lang> (Format 11+)
The author(s) in short form of the quest in the associated language.

### languages_authors_short.<lang> (Format 11+)
The author(s) in short form of the quest in the associated language.

### package_url (Format 11+)
Location from which to download quest

### latest_update (Format 11+)
A date string showing when quest was updated, uses [this[https://docs.microsoft.com/en-us/dotnet/api/system.datetime.parse?view=netframework-4.8#StringToParse]] documentation for format:
https://docs.microsoft.com/en-us/dotnet/api/system.datetime.parse?view=netframework-4.8#StringToParse

## Text
### quest.name
Name of the quest.

### quest.description
Optional description, [[this|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used.

### quest.authors (Format 5+)
Optional authors, [[this|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used.

Back to [[QuestIniDetails]].