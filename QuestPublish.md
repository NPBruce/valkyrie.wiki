# Data Location

On Windows the user quest data is stored in `%AppData%/Valkyrie` (just copy this line and past it into your Windows Explorer adress bar. It should lead you to `C:\Users\<user>\AppData\Roaming\Valkyrie`).

Quests can either be individual file(s) in their own directory or they can be included in a [[Valkyrie package file|ValkyriePackage]].

# Package Files

Package Files are zip files with a `.valkyrie` extension that contain one or more quests. To extract rename it to `.zip` and use a zip extractor (like [7zip](http://www.7-zip.org) or [WinRAR](http://www.rarlab.com/download.htm)). To create zip the contents of your quest directory and rename the file to have a `.valkyrie`, instead of a `.zip` extension (On Windows you may need to [activate extensions for known file types](https://support.microsoft.com/en-us/help/865219/how-to-show-or-hide-file-name-extensions-in-windows-explorer) to be able to rename the extension).

See also [[ValkyriePackage]].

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