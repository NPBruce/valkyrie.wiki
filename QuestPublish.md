# Data Location

On Windows the user quest data is stored in `%AppData%/Valkyrie` (just copy this line and paste it into your Windows Explorer adress bar. It should lead you to `C:\Users\<user>\AppData\Roaming\Valkyrie`).

Quests can either be individual file(s) in their own directory or they can be included in a [[Valkyrie package file|ValkyriePackage]].

# Download Store
Quests are stored here:
https://github.com/NPBruce/valkyrie-questdata/tree/master/source

Users can create a pull request to add their quest, or send it to a developer to ask for inclusion.

Once added, the build script is used to create a valkyrie package of the quest and add the package to the online store here:

https://github.com/NPBruce/valkyrie-store/tree/master

This repository is used by Valyrie itself.

For pre-release builds Valkyrie uses this instead:
https://github.com/NPBruce/valkyrie-store/tree/development

This allows for new formats to be tested prior to release.

Back: [[QuestGuide]]