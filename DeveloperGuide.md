# Developer Guide
This contains key information to work on Valkyrie, but may not be complete and/or up to date.  If in doubt, just ask.  Before making changes it is a good idea to get in contact, to avoid duplicated work or conflicting design direction.

## Translations

See the specific [[Translations]] page.

## Source Control
Valkyrie is stored on github, you are here!  The official page is a personal page of NPBruce, but anyone can fork it, make changes and submit pull requests.  Issues are also open for bug reports and feature requests.

### master
The master branch contains the stable version of Valkyrie.  When a development version is ready for release it is merged to this branch.  When a bug fix is applied to the stable release it is branched from and merged to here, and merged to the development branch.

### development
This branch is where all non critical bugs and features are done.  As a general rule all work is branched from and merged to this branch.  It is recommended that you use NPBruce/development and <user>/feature branches without multiple origins in git.

### tags
All releases are tagged when built and uploaded.  Once an upload is made the version must be changed and a new tag created if any changes are required.

## Versions
### Major Versions
Currently 1, this will update on significant milestones worthy of external note.  Adding stable Imperial Assault support is the current target for version 2.

### Minor Versions
This is incremented for all features and non-critical bug fix releases.  It may have a quest format increment as part of the release.  As far as possible existing save games are to be supported.

### Patch Versions
This is incremented for critical bug fixes that cannot wait for the next minor release.  It is not allowed to increment the quest format.

### Prerelease Versions
All builds ending in a letter are prerelease builds for testing.

### Quest Format
Incremented whenever non back compatible changes are made to the quest data.  See [[QuestFormat]].

## Development Environment
### Git
You will need Git to work on the project.  A GUI like Sourcetree may also be helpful.

### Text Editor
You will need one for various things, as a general rule all files are unicode, so any unicode editor will be fine.  Please do not use notepad, it is very good at breaking file formatting.

### Unity
There are some things you can do without Unity, but most things will require you do build/run with Unity.  At the time of writing Valkyrie uses 5.6.1f1. The free version of Unity is required. It is recommended to install it to the default dir `C:\Program Files\Unity`.

### Visual Studio
Visual Studio is used to edit code within Unity, however there are other options here if you want to set something else up, or just use a text editor.  The free version is fine.  Additionally there is a solution under 'libraries' which is a a Visual Studio product, but this can be edited without VS if required.

## Building
### All
On windows the entire project can be built for all supported platforms using the provided build.bat provided:

1. .NET framework 4.0.30319 is installed
1. Unity is installed

For packaging 7-zip must be  installed in `C:\Program Files\7-Zip\` and nsis must be installed.

### Libraries
The libraries solution can be built in Visual Studio, or using msbuild.  Note that the output of this build is also under version control, so that unity can be used without needing to build this.

### Unity
The unity project can be built in unity manually. To debug click on `Project/Assets/Scenes/Game`. Press the "Open" button in the "Inspector". You can then open up any source file (for example `Project/Assets/Scripts/Game`). Visual Studio will start. Set a beakpoint anywhere and press the play button in Unity.

## Release

### PreRelease
1. Update version number
1. Update questdata version (if required)
1. build.bat
1. Test
1. Tag
1. Write changelog against tag
1. Upload build against tag
1. Release

### Minor Release
1. Merge to master from development
1. Update version number
1. build.bat
1. Test
1. Tag
1. Write changelog against tag
1. Upload build against tag
1. Release

### Patch Release
1. Merge to master from fix branch
1. Update version number
1. build.bat
1. Test
1. Tag
1. Write changelog against tag
1. Upload build against tag
1. Release

## Android

See: [[DeveloperGuideAndroid]]