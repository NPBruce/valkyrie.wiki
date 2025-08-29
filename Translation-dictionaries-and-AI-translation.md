# Translation dictionaries
When translating content you can use the dictionaries on the bottom of this page for translations of common wording.

This can also be helpful when using AI tools for translation:
1. Open the download dictionary .csv file below for Descent or Mansions of Madness and download it (see image below).
<img width="825" height="282" alt="downloadFileFromGitHubImage" src="https://github.com/user-attachments/assets/50d34fb0-1406-413f-bd44-c399d0f9ca34" />

2. Then in your AI tool (e.g. ChatGPT) attach the CSV file (e.g. `MansionsOfMadness_LocalizationDictionary.csv`) and a .txt that contains your text to translate (e.g. `localization.english.txt`).
3. Then use a prompt like the following for translation. Ensure to update translation language information (`from English to German`) and csv file name (`from the "MansionsOfMadness_LocalizationDictionary.csv"`):

## AI translation prompt
```
You are a translation expert.

Translate the following text from the attached file "localization.english.txt" from English to German.

1. General translation rules
- Preserve placeholders (e.g., `{type}`, `{heart}`, `{var:StartXpNormal}`).
- Preserve HTML or formatting tags (e.g., `<i>`, `<b>`, `\n`).
- Preserve proper nouns (e.g., `"Ettin"`, `"Chaos-Pool"`).
- Preserve programming references (e.g., 'EventName.buttonX,…', 'EventName.text,…', 'quest.description,', 'UIIntroductionText.uitext,')
- Do not add any line breaks.
- Do not add any trailing or leading spaces.

2. Skip rules
- Skip changes if the text is empty or contains only symbols (e.g., `|||`).
- Preserve all original line breaks, order, and structure.
- Preserve quotation marks (e.g. ").

3. Language specific translation rules for German language
- Adjust pronouns:
  - `You` → `Ihr` (subject)
- Maintain imperative mood for instructions:
  - `Place` → `Platziert`
  - `Enter` → `Betretet`

4. Translation dictionary
If possible, use a dictionary from the "MansionsOfMadness_LocalizationDictionary.csv" file attached.

5. Return format
As an answer, only return the translated text.
```

## AI translation tricks
Sometimes the translation files are very big, which causes many AI engines to fail or start hallucinating. In this case, try splitting the translation file into multiple smaller ones (e.g., take lines `1-200`, `201-400`, etc.) and then try using those files instead. 

# Descent Translation dictionary
You can find the dictionary for Descent translation here:

https://github.com/NPBruce/valkyrie/blob/master/docs/translation/Descent_LocalizationDictionary.csv


# Mansions of Madness Translation dictionary
You can find the dictionary for Mansions of Madness translation here:

https://github.com/NPBruce/valkyrie/blob/master/docs/translation/MansionsOfMadness_LocalizationDictionary.csv

# Dictionary updates
Updates or adding new content to the dictionary files are always welcome. You can open a Pull request or GitHub issue to post the updates, and a project administrator will validate them afterwards.

Please ensure that the values in the csv file are always encapsulated in quotes:

**Do**

﻿"English","German","Spanish","Italian","Portuguese","French","Chinese","Czech","Japanese","Korean","Polish","Russian"
"on 1A","auf 1A",,,,,,,,,,

**Don't do**

English,German,Spanish,Italian,Portuguese,French,Chinese,Czech,Japanese,Korean,Polish,Russian
on 1A,auf 1A,,,,,,,,,,
