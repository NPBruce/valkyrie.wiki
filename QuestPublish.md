# Data Location

On Windows the user quest data is stored in `%AppData%/Valkyrie` (just copy this line and paste it into your Windows Explorer adress bar. It should lead you to `C:\Users\<user>\AppData\Roaming\Valkyrie`).

Quests can either be individual file(s) in their own directory or they can be included in a [[Valkyrie package file|ValkyriePackage]].

# Download Store
Quests are stored here:
https://github.com/NPBruce/valkyrie-questdata/tree/master/source

Users can create a pull request to add their quest, or send it to a developer to ask for inclusion.

To publish by pull request, you just have to:
1. Goto https://github.com/NPBruce/valkyrie-questdata press the "Fork" Button. Click on your user icon and goto "Your Profile". Click on your own "valkyrie-questdata" repository.
1. Navigate to: `https://github.com/<your username here>/valkyrie-questdata/tree/master/source/<game type here ("MoM" or "D2E")>`
1. Add a sub folder with by pressing on "Create New File", input `<scenario name>/quest.ini`. Then drag your quest.ini in the window. Press "Commit File".
1. Drag all the other files in your browser window to upload them all into the folder. Confirm with "Commit Changes".
1. After that go from "Code" to "Pull Request" and create one in `NPBruce/master` there. 

Once the new files are added, the build script is used to create a valkyrie package of the quest and add the package to the online store here:

https://github.com/NPBruce/valkyrie-store/tree/master

This repository is used by Valyrie itself.

For pre-release builds Valkyrie uses this instead:
https://github.com/NPBruce/valkyrie-store/tree/development

This allows for new formats to be tested prior to release.

Back: [[QuestGuide]]