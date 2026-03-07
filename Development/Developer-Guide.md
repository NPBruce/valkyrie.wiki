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

### Quest Format
Incremented whenever non back compatible changes are made to the quest data.  See [[QuestFormat]].

## Development Environment
### Git
You will need Git to work on the project.  A GUI like Sourcetree may also be helpful.

### Text Editor
You will need one for various things, as a general rule all files are unicode, so any unicode editor will be fine.  Please do not use notepad, it is very good at breaking file formatting.

### Unity
There are some things you can do without Unity, but most things will require you do build/run with Unity. The free version of Unity is required. It is recommended to install it to the default dir `%ProgramFiles%\Unity`. 

Don't use Unity Hub (or some paths to build won't work), use the default Unity installation. 

:warning: If you still want to use Unity Hub make sure to copy or remap the `UnityEngine.dll` file that gets installed by Unity Hub (e.g. from `C:\Program Files\Unity\Hub\Editor\2018.4.29f1\Editor\Data\Managed\UnityEngine\UnityEngine.dll`). Otherwise the projects will not find the unity dll because the dll is currently has a fixed mapping (see [this file](https://github.com/NPBruce/valkyrie/blob/6583579c483389a35fdf6dfb2049d24c22e14258/libraries/ValkyrieTools/ValkyrieTools.csproj#L41) for mapping) to the following folder: `C:\Program Files\Unity\Editor\Data\Managed\UnityEngine.dll`.

### Visual Studio
_Visual Studio_ (e.g. VS 2022) is used to edit code within Unity, however there are other options here if you want to set something else up, or just use a text editor. The free _[Visual Studio Community](https://visualstudio.microsoft.com/de/vs/community/)_ version is fine. 

Please be sure to follow [this](https://learn.microsoft.com/en-us/visualstudio/gamedev/unity/get-started/getting-started-with-visual-studio-tools-for-unity?pivots=windows#add-a-version-of-visual-studio-that-isnt-listed) manual to set up Visual Studio correctly and to enable debugging.


There are two solution files. The primary is `unity\unity.sln` and additionally there is a solution `libraries\libraries.sln`, which is a Visual Studio product, but this can be edited without VS or build using the `build.ps1`, if required. 

ℹ️  **If you want to build the main solution (`unity.sln`) manually from within Visual Studio you will first need to build the library project (`libraries\libraries.sln`) in `Release` mode.**

### Open JDK
`java-1.8.0-openjdk-1.8.0.212-3` is used to sign the Android release. By default, it points to `%ProgramFiles%\RedHat\java-1.8.0-openjdk-1.8.0.212-3\bin`. You can change it by adding a %JDK_HOME% environment variable. You can get it from [RedHat](https://developers.redhat.com/products/openjdk/download/).

### Android Studio
Android Studio is used to keep the Android SDK up to date, sinced Google deprecated other GUI Updater. The Android SDK location can be changed via the `%ANDROID_SDK_ROOT%` environment variable. The default dir points to `%LOCALAPPDATA%\Android\Sdk`.

The current build tools used are `%ANDROID_SDK_ROOT%\build-tools\28.0.3`, you can changed the path to your own location via the environment variable `%ANDROID_BUILD_TOOLS%`.

### Nullsoft Scriptable Install System (NSIS)

Is used to build the Windows installer

## Building
### All
On windows the entire project can be built for all supported platforms using the provided build.ps1 (there is also obsolete build.bat available as alternative) provided:

1. .NET framework 4.0.30319 is installed
1. [Unity 2018.4.29f1](https://unity3d.com/es/unity/whats-new/2018.4.29) is installed
1. Android Studio is installed
1. Android build tools 28.0.3 are installed (29.0.0-rc3 must be deleted if present or Unity won't build)
1. Open JDK 1.8.0 212-3 is installed
1. Android SDK 29 target or higher is installed.

For packaging 7-zip (64 bit) must be installed in `%ProgramFiles%\7-Zip` and NSIS must be installed in `%ProgramFiles(x86)%\NSIS`.

### Libraries
The libraries solution can be built in Visual Studio, or using msbuild. Note that the output of this build is no longer under version control, so you have to use the `build.ps1` or the `libraries.sln` (build the whole solution as a Release) once, in order to create the assemblies.

ℹ️  **If you want to build the main solution (`unity.sln`) manually from within Visual Studio you will first need to build the library project (`libraries\libraries.sln`) in `Release` mode.** Otherwise the Unity project might have problems locating dlls [FFGAppImport](https://github.com/NPBruce/valkyrie/tree/master/libraries/FFGAppImport) and [ValkyrieTools](https://github.com/NPBruce/valkyrie/tree/master/libraries/ValkyrieTools)



### Unity
The unity project can be built in unity manually. 

To build just for windows you can directly build from within Unity Editor: 
- File > Build settings > Build
or
- File > Build & Run

<img width="298" height="371" alt="grafik" src="https://github.com/user-attachments/assets/b363c81d-f7d3-43f5-a07a-b243d8d5e392" />



### Debugging
To debug click on `Project/Assets/Scenes/Game`. Press the "Open" button in the "Inspector". You can then open up any source file (for example `Project/Assets/Scripts/Game`). Visual Studio will start. Set a beakpoint anywhere and press the play button in Unity.

## Logs
* Debug build: `%LOCALAPPDATA%\Unity\Editor\Editor.log`
* Release build: `%LOCALAPPDATA%Low\NA\Valkyrie\output_log.txt`

## Release
After the [build pipeline](https://github.com/NPBruce/valkyrie/wiki/Build-Pipeline-(Github-Action)) ran successfully you can use the created artifacts for a GitHub Release.

**Keep in mind that for a new Release also the release number needs to be increased in Vakyrie code files. For more details see [this details below](https://github.com/NPBruce/valkyrie/wiki/Developer-Guide#release).**

When running the [build pipeline](https://github.com/NPBruce/valkyrie/wiki/Build-Pipeline-(Github-Action)) you can decide to create a release automatically by checking checkbox `Create release`. By checking checkbox `Draft release` the release will be marked as draft and checkbox `Pre release` to decide if the release is a pre-release (see more information on those two states [here](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)).

<img width="407" height="316" alt="releasePipelineActionButton" src="https://github.com/user-attachments/assets/d962d0dc-ed74-4aae-a35c-eace3a103d11" />

If you want to create a new release manually you need to download the [Artifacts](#Artifacts) and then re-upload when [manually creating a new GitHub release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release).

### Version number
1. Update version number in both `unity\Assets\Resources\version.txt` and `unity\Assets\Resources\prod_version.txt` **in the branch where the changes have been made**.
2. For releases (BETA or MAJOR), ensure second line in the file is set to both files indicating the release type. For example:
   ```
   3.12
   BETA
   ```
   Or for major final releases:
   ```
   3.12
   MAJOR
   ```
3. Update [questdata version](https://github.com/NPBruce/valkyrie/wiki/QuestFormat) (if required)
4. Run build pipeline.
5. Download [artifacts](https://github.com/NPBruce/valkyrie/wiki/Build-Pipeline-(Github-Action)#artifacts) and test your changes.
6. [Manually create a new GitHub release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release). Ensure to add release notes linking to the solved issues (see [example 2.6.0](https://github.com/NPBruce/valkyrie/releases/tag/release%2F2.6%2F2.6.0))

#### Beta version number
When `BETA` or `beta` is included in the version tracking files (or historically, when a minor version number like `3.12.1` was set), a beta label will be shown in the app on the top right of the main menu screen (see image below).

<img width="714" height="359" alt="grafik" src="https://github.com/user-attachments/assets/1975dea5-d7ea-4bf3-bbd5-3ebeece7c413" />

### Detailed Versioning logic
- Numeric Precedence: The numeric parts (`3.20` vs `3.15`) are compared first. If the numbers are different, that's the final result.` 3.20 BETA` correctly shows as newer than `3.15 MAJOR`.
- Release Hierarchy: If the numeric parts are identical, it applies this hierarchy: Beta (1) < Stable (2) < Major (3).
   - Moving from `3.20 BETA` to `3.20` (Stable) -> Upgrade
   - Moving from `3.20` (Stable) to `3.20 MAJOR` -> Upgrade
- Legacy Compatibility: If a version has no suffix (like older releases), it is treated as Stable (2). This ensures that old versions without labels correctly trigger updates to newer Beta or Major releases based on their numbers.
Different Component Counts: A version like `3.20.1` is detected as a Beta because it has 3 components. Thus, `3.20.1` -> `3.20` (Stable) is correctly identified as an Upgrade.

## Android

See: [[Developer-Guide-Android]]

## Repository Mirrors

https://gitlab.com/redwolf2/valkyrie