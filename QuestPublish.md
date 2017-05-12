# Data Location

User quest data is stored in %AppData%/Valkyrie/

Quests can either be individual file(s) in their own directory or they can be included in a Valkyrie package file.

# Package Files

Package Files are zip files with a .valkyrie extension that contain one or more quests. To extract rename to .zip and use a zip extractor. To create zip one or more quests and rename the file to have a .valkyrie extension.

# Download Store
Quests are stored here:
https://github.com/NPBruce/valkyrie-questdata/tree/master/source

Users can create a pull request to add their quest, or send it to a developer to ask for inclusion.

Once added, the build script is used to create a valkyrie package of the quest and add the package to the online store here:

https://github.com/NPBruce/valkyrie-store/tree/master

This repository is used by Valyrie itself.

For prerelease builds Valkyrie uses this instead:
https://github.com/NPBruce/valkyrie-store/tree/development

This allows for new formats to be tested prior to release.

Back: [[QuestGuide]]