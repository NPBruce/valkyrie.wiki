![Valkyrie](https://raw.githubusercontent.com/NPBruce/valkyrie/master/web/banner.png)

Valkyrie GM for Fantasy Flight Board Games

Includes editor for user built scenarios/quests. See [this video](https://www.youtube.com/watch?v=9X4OnSGBMlU) for a short introduction.

[![][2]][1]

(https://github.com/NPBruce/valkyrie/releases/latest)

Requires the install of the FGG app related to the boardgame you want to play:
* **Descent: Journeys in the Dark (Second Edition)** requires the [Descent: Road to Legend app](http://store.steampowered.com/app/477200/).
* **Mansions of Madness Second Edition** requires the [Mansions of Madness app](http://store.steampowered.com/app/478980/).

# Looking for help
Valkyrie has a large community of helpers all around the globe but we are currently missing a developer.

Therefore the project is looking for a developer to help implement key changes and enhancements to keep the app up to date; please reach out in Valkyrie [Discord server](https://discord.gg/yrVeSVt) (channel #app-development) if you are interested to help!

The project is based on Unity but is mainly written in C#.

## Windows

[Demonstration Video](https://www.youtube.com/watch?v=NGMZqCx6YoA)

Run the installer and install to desired location, then start Valkyrie.

The import might take a minute, so don't be too hasty.
If import does not complete or is not working, please check out the [[Troubleshooting]] section.

## Mac OS

Mac OS [Gatekeeper](https://support.apple.com/en-us/HT202491) must be disabled:

1. In the Finder, locate the app you want to open. Don’t use Launchpad to do this. Launchpad doesn’t allow you to access the shortcut menu.
1. Press the Control key and click the app icon, then choose Open from the shortcut menu.
1. Click Open.

The app is saved as an exception to your security settings, and you can open it in the future by double-clicking it just as you can any registered app.

If importing does not complete, please attempt to run Valkyrie at elevated privileges.

Also make sure, you have folder permissions. Move your Valkyrie download to the folder Applications inside the Finder app. Then run `chmod +x /Applications/Valkyrie.app/Contents/MacOS/Valkyrie` in the Terminal app.

## Linux

For Linux there is no automatic import either:

1. Copy content/\<type\>/ffg from another imported installation or
1. Run with -import \<location\> where \<location\> is Road to Legend or Mansions of Madness data. For example `/home/<username>/.local/share/Steam/steamapps/common/Descent Road to Legend` for Road to Legend.

## Android

If you already have a version of Valkyrie installed, please uninstall it first.

1. Install the official app using the Google Play Store:
   * [Mansions Of Madness](https://play.google.com/store/apps/details?id=com.fantasyflightgames.mom)
   * [Road to Legend](https://play.google.com/store/apps/details?id=com.fantasyflightgames.rtl)

1. Start the official app and wait until the loading is complete (the wait cursor inside the main menu is gone). Enable "Unknown Sources" under Settings → Security → Unknown Sources. Copy the valkyrie APK file to your device. Run the valkyrie APK to install. After the install, you will find an app named 1. "Valkyrie" in your list of apps. Run it. Allow all permissions the app requests. Press the "Import" button inside the Valkyrie app. The import might take a while. After the import you are able to run the desired game type.
1. If you get a black screen (could also be caused issues by Android 11 or later mentioned below), please go to app settings and check that `Storage` permissions are on (image below may differ depending on your Android device).
![grafik](https://user-images.githubusercontent.com/58113888/220174914-f63b83bb-c83f-40db-90a4-f923932eeb1c.png)
1. If the import fails, make sure you have enough internal storage space available. Each game type requires up to 300 MB. To be extra sure, have 1 GB of free space available.

### Support for Android 11 and later versions
To use Android on an Android Device with `Android 11 or Android 12` the following additional steps are necessary:

:warning: **These steps may vary depending on your device manufacturer.**

1. Go to your Android Settings > Apps & Notifications
2. Select Advanced or the three dots at the top-right corner – users might see either option depending on their device
3. Select Special App Access
4. Choose Install Unknown Apps
5. Select the switch for the Valkyrie entry to be selected.
![grafik](https://user-images.githubusercontent.com/58113888/208243791-9528c17e-5047-4ba5-bb76-aa316f866977.png)

### Android 13 and later
For Android 13 and later versions please check [this article](https://github.com/NPBruce/valkyrie/wiki/Troubleshooting#android-13).

## Fire OS

Use the Android version of Valkyrie, it will also work on Fire OS.

You have to download and install the official OBB file manually (You can get it at https://apkplz.net) 

Copy the file to `<storage>/Android/obb/<game>` (If the path doesn't exist, create it)
* `<storage>` should be the "Internal Storage". `/storage/emulated/0` in most of the cases. 
* `<game>` must be either 
  * Mansions of Madness: `com.fantasyflightgames.mom/main.906.com.fantasyflightgames.mom.obb`
  * Road to Legend: `com.fantasyflightgames.rtl/main.459.com.fantasyflightgames.rtl.obb`

Enable "Unknown Sources" under Settings → Security → Unknown Sources. Copy the valkyrie APK file to your device. Run the valkyrie APK to install. After the install, you will find an app named "Valkyrie" in your list of apps. Run it. Allow all permissions the app requests. Press the "Import" button inside the Valkyrie app. The import might take a while. After the import you are able to run the desired game type.

## iOS

While we don't ship a client due to Apples forced App Store requirements, you can stream Valkyrie to iOS from your Windows PC using a screen share software of your choice like [Splashtop Personal](https://www.splashtop.com/personal).

# See Also

[[Quest Creation Guides|https://github.com/NPBruce/valkyrie/wiki/QuestGuide]]

[[Roadmap|https://github.com/NPBruce/valkyrie/milestones]]

[[Valkyrie Development|Developer-Guide]]

[[Discord|https://discord.gg/yrVeSVt]]

[[Valkyrie Play Statistics|https://goo.gl/xgxdMb]]

[1]: https://github.com/NPBruce/valkyrie/releases/latest
[2]: https://raw.githubusercontent.com/NPBruce/valkyrie/master/wiki/ButtonDownload.png (https://github.com/NPBruce/valkyrie/releases/latest)
