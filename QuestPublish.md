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

# From 1.4 onwards (prerelease):

## Create Package
There is a create package option in the tools menu of the editor.  It will create a directory on the desktop which contains:

1. A package file all all quest content
1. A ini file with the quest meta data
1. The quest thumbnail image (if used)

It is important to ensure that there are no spaces in any file names.  If there are spaces in the package name rename the directory from inside `%AppData%/Valkyrie`.  If there are spaces in the thumbnail image rename it and update any references to the image in the editor.

Also note that any quests which are included in the pacakged quest directory will be included in the same package.

## Upload
These three files must be uploaded to the internet with the same path, and so that public http/https requests can be used to download the files.  It is recommended to use github, you can create your own repository add the files, though other services can also be used.

## Add to Listing
Submit an issue here:
https://github.com/NPBruce/valkyrie/issues/new
To request the quest be added to the Valkyrie download listing.  You must provide the address at which the files are available.

## Update
The package can be updated at any time by the author.  If manually updating files it is recommended to change the 'version' inside the ini file to let Valkyrie know that an update is available (the create package tool will do this automatically).

An issue will need to be raised to update one of the following:
1. Package title in any language
1. Remove the package
1. Change the download location

Back: [[QuestGuide]]