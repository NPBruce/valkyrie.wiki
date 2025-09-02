# Translations
This article explains how to create translations for the Valkyrie app itself and for scenarios/quests.

## Valkyrie

Translation data for Valkyrie can be found in:

`<install location>\valkyrie_Data\StreamingAssets\text`

These files can be edited with a text editor and tested with Valkyrie.  To submit changes open a new issue and attach the file, or submit a pull request if you know how to do so.  Additional languages require a Valkyrie change, and can be tested by replacing one of the supported languages.

## MoM Packs

MoM content packs have some additional language data here:

`%userprofile%\Documents\valkyrie\valkyrie\build\batch\valkyrie_Data\StreamingAssets\content\MoM\base`

Submit changes as above, additional language files are added into content_pack.ini

## Scenarios/Quests

Each quest has a set of Localization files that can be translated.  Any text edited in Valkyrie will be saved as your current language setting. **Please see the author for submitting translations.**

If you are the owner of the scenario you can directly open the scenario folder and open one of the translations files. If you are not the owner the scenario you need to download the scenario from scenario list in valkyrie and afterwards go to `%userprofile%\AppData\Roaming\Valkyrie\Download` and afterwards unpack (e.g. using 7zip or build in unpack tools) the scenario file you want to translate (e.g. `MyScenario.valkyrie`).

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

## To replace Pictures and audio content

You can add translation for your audio and pictures by adding a new directory per languages in your scenario directory.
Files should have the exact same name as the file they should replace.

Example:
You create scenario in your native language (this would be the default language for your scenario)

```
-- [Scenario1]
----- quest.ini (default language - your native language)`
----- events.ini (path to file)`
----- UI.ini (path to file)`
----- sound1.ogg (your native language)`
----- image1.jpg (your native language)`
```

next you want add translate

```
-- [Scenario1]
----- quest.ini (default language - your native language, add new language)
----- events.ini (path to file)
----- UI.ini (path to file)
----- sound1.ogg (your native language)
----- image1.jpg (your native language)
----- [New language] (example Spanish, create new folder "Spanish")
--------- sound1.ogg (add file)
--------- image1.jpg (add file)
```

A scenario example is available here : https://drive.google.com/open?id=1C2x_lnVFHzRpt9JmsKC6c1B8XNCIcT3l

# AI translation
See [this article](https://github.com/NPBruce/valkyrie/wiki/Translation-dictionaries-and-AI-translation) for more information how to use AI for translation.

# Translation best practices
The following rules help scenario translators to translate your scenarios more easily.

## Prevent repeated texts using qst variable
If a scenario has only the master file and no child files, it is a good idea to rework the master file and replace all duplicate values with `{qst:<key>}` references and add new lines with unique keys for values that appear a lot.

### Replace single duplicate words
One example could be replacing the `Continue` for the event continue button.

Instead of this
```
.,English
ContinueButton,Continue
EventStartRound.button1,Continue
EventEndRound.button1,Continue
TokenSearch2Players1.button1,Continue
TokenSearch2Players2.button1,Continue
TokenSearch3Players.button1,Continue
TokenSearch4Players.button1,Continue
```
Use this: 
```
.,English
ContinueButton,Continue
EventStartRound.button1,{qst:ContinueButton}
EventEndRound.button1,{qst:ContinueButton}
TokenSearch2Players1.button1,{qst:SearchButton}
TokenSearch2Players2.button1,{qst:SearchButton}
TokenSearch3Players.button1,{qst:SearchButton}
TokenSearch4Players.button1,{qst:SearchButton}
```

### Replace duplicate text passages
You can also use this for longer texts.

Before:
```
TokenPedestalRedSet1.text,"<i>This plain stone pedestal stands approximately four feet in height.  The flat surface at the top of the pedestal looks like it was designed to support a heavy object.</i>\n\nAs an action, an adjacent hero carrying a bust may place that bust on the pedestal."
TokenPedestalWhiteSet1.text,"<i>This plain stone pedestal stands approximately four feet in height.  The flat surface at the top of the pedestal looks like it was designed to support a heavy object.</i>\n\nAs an action, an adjacent hero carrying a bust may place that bust on the pedestal."
TokenPedestalBlueSet1.text,"<i>This plain stone pedestal stands approximately four feet in height.  The flat surface at the top of the pedestal looks like it was designed to support a heavy object.</i>\n\nAs an action, an adjacent hero carrying a bust may place that bust on the pedestal."
```

After

```
TokenPedestal,"<i>This plain stone pedestal stands approximately four feet in height.  The flat surface at the top of the pedestal looks like it was designed to support a heavy object.</i>\n\nAs an action, an adjacent hero carrying a bust may place that bust on the pedestal."
TokenPedestalRedSet1.text,{qst:TokenPedestal}
TokenPedestalWhiteSet1.text,{qst:TokenPedestal}
TokenPedestalBlueSet1.text,{qst:TokenPedestal}
```

### Replace partially duplicate text passages
You can also use this to only replace parts of the text:

Before:
```
Spawn9BReinforceNaga.text,"<i>Something large and menacing approaches from one of the nearby chambers!</i>\n\nPlace a {type} on 9B as shown, respecting group limits."
Spawn9BReinforceNaga.button1,Continue
Spawn9BReinforceWendigo.text,"<i>Something large and menacing approaches from one of the nearby chambers!</i>\n\nPlace a {type} on 9B as shown, respecting group limits."
Spawn9BReinforceWendigo.button1,Continue
Spawn9BReinforceArachyura.text,"<i>Something large and menacing approaches from one of the nearby chambers!</i>\n\nPlace a {type} on 9B as shown, respecting group limits."
Spawn9BReinforceArachyura.button1,Continue
Spawn9BReinforceMerriod.text,"<i>Something large and menacing approaches from one of the nearby chambers!</i>\n\nPlace a {type} on 9B as shown, respecting group limits."
```

After:
```
SomethingApproach,<i>Something large and menacing approaches from one of the nearby chambers!</i>
Spawn9BReinforceNaga.text,"{qst:SomethingApproach}\n\nPlace a {type} on 9B as shown, respecting group limits."
Spawn9BReinforceWendigo.text,"{qst:SomethingApproach}\n\nPlace a {type} on 9B as shown, respecting group limits."
Spawn9BReinforceArachyura.text,"{qst:SomethingApproach}\n\nPlace a {type} on 9B as shown, respecting group limits."
Spawn9BReinforceMerriod.text,"{qst:SomethingApproach}\n\nPlace a {type} on 9B as shown, respecting group limits."
```


## Use variables for numbers
For any balancing related numbers in a text ensure to use variables in texts to prevent that you need to change a number in multiple files.

Instead of this
```
GoldFound.text,You gained 25 Gold.
```
Use this: 
```
GoldFound.text,You gained {var:GoldFoundAmount} Gold.
```

## Watch out for {type} placeholder and plural
In english language you can often just add a the character s to a word to make it. You could also use this for placeholders like the spawn monster name placeholder {type} (which will be replaced by the spawn name e.g. `zombie` to make it plural (`zombies`).

Better don't do this because in other languages this construct does not work.

Instead better write something like `monster of the {type} group`.