# Translations

## Valkyrie

Translation data for Valkyrie can be found in:

`<install location>\valkyrie_Data\StreamingAssets\text`

These files can be edited with a text editor and tested with Valkyrie.  To submit changes open a new issue and attach the file, or submit a pull request if you know how to do so.  Additional languages require a Valkyrie change, and can be tested by replacing one of the supported languages.

## MoM Packs

MoM content packs have some additional language data here:

`%userprofile%\Documents\valkyrie\valkyrie\build\batch\valkyrie_Data\StreamingAssets\content\MoM\base`

Submit changes as above, additional language files are added into content_pack.ini

## Scenarios/Quests

Each quest has a set of Localization files that can be translated.  Any text edited in Valkyrie will be saved as your current language setting.  Please see the author for submitting translations.

The translation files have lines in the format `<key>,<value>`. The first line of a translation file should start with `.,<language name>` (for example `.,German` for a german translation file). In most scenarios the `Localization.English.txt` file is the master file. All keys that are missing in the child files (for example `Localization.German.txt`) will be taken from the master file. That's the reason, why most child files are much smaller. In most of the cases all lines with the value `{qst:<key>}` don't have to be copied to the child file. All lines that don't need to be translated, don't need to be copied over. Make sure to add your language file to the `quest.ini`:

```
[Quest]
...
defaultlanguage=English
...
[QuestText]
Localization.English.txt
Localization.Spanish.txt
Localization.German.txt
Localization.French.txt
...
```

If a scenario has only the master file and no child files, it is a good idea to rework the master file and replace all double values with `{qst:<key>}` references and add new lines with unique keys for values that appear alot like "Continue".