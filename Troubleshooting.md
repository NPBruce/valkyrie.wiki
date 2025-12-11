# How to Provide Logs for Bug Reports
When reporting a bug in Valkyrie, providing a **log file** is often critical for developers to understand what went wrong.
Starting with the latest version, you can easily export your logs directly from the game.
## Android Users
On Android, log files are retrieved via the "Share" feature.
1.  Open Valkyrie and recreate the bug if possible.
2.  Go to the **Options** menu.
3.  Tap the **Export Log** button (top-right corner).
4.  Your phone's sharing menu will open. Select **Gmail** (to email yourself), **Google Drive**, or any file manager app to save the file.
5.  Attach the saved `session.log` file to your GitHub issue or bug report.
> **Note:** The log file is reset every time you restart the app. Please export the log **immediately** after the issue occurs, before closing the app fully.
## Desktop Users (Windows / macOS / Linux)
On PC/Mac, the logs are stored in a file on your computer.
1.  Open Valkyrie.
2.  Go to the **Options** menu.
3.  Click the **Export Log** button (top-right corner).
4.  A file explorer window will open showing the folder containing your log file.
    *   **Windows**: Look for `Player.log`.
    *   **macOS/Linux**: Look for `Player.log`.
5.  Drag and drop the `Player.log` file into your GitHub issue description to attach it.
---

## Log file path
If you are unable to access the Options menu (e.g., the game crashes on startup), please check you can find log files here:
Log files can be found at the following locations:

|Operating system|Log file folder|Log file path|
|--|--|--|
|Android|`/storage/emulated/0/Android/data/com.bruce.valkyrie/files`|`/storage/emulated/0/Android/data/com.bruce.valkyrie/files/session.log`|
|Linux|`~/.config/unity3d/NA/Valkyrie`|`~/.config/unity3d/NA/Valkyrie/Player.log`|
|Mac|`~/Library/Logs/NA/Valkyrie`|`~/Library/Logs/NA/Valkyrie/Player.log`|
|Windows|`%LOCALAPPDATA%Low\NA\Valkyrie`|`%LOCALAPPDATA%Low\NA\Valkyrie\Player.log`|


## Black screen on startup
To work correctly Valkyrie needs to import data from the official Mansions and Madness/Descent Road to Legend app. This data is copied from the app data folders of those apps. Due to security restrictions in Android 11 or higher Valkyrie might not be able to execute this import.

Multiple workarounds have been added to prevent that Valkyrie can still access the app folders.

### What happens when the import fails?
The app loads fine and reaches main menu fine but it is unable locate the Descent/Mansions of Madness app content, displaying `Unable to locate Road to Legend`/`Unable to locate Mansions of Madness`. This happens because the Valkyrie app is not allowed to access the folder for the Descent /Mansions of Madness app anymore.

### Android 11 and 12
For **Android 11 and 12** you need to give the app permission `Install unkown apps` in Android settings. See [this](https://github.com/NPBruce/valkyrie/wiki#support-for-android-11-and-later-versions) manual for details.

### Android 13
On Android 13 the folder selection for the Mansions of Madness/Descent Road to Legend App does not automatically select the correct folder but instead goes to the Root folder of the device:
![grafik](https://github.com/NPBruce/valkyrie/assets/58113888/26d6ba97-bcda-4805-99ee-ed03f2a352af)

In this case the only workaround is too reset the official Files App for Android to its default state:
1. Install [Total commander](https://play.google.com/store/apps/details?id=com.ghisler.android.TotalCommander).
1. In Total Commander, go to the home folder and from there to "Installed Apps".
1. Search for the app "Files" and click on it.
1. In the properties of the app, click on the 3 dots in the upper right corner and select "Uninstall updates".
1. Repeat the two previous steps if you also have an app called _Files by Google_.
1. Afterwards try import in Valkyrie again.
1. The import should now automatically select the correct folder:
<img src="https://github.com/NPBruce/valkyrie/assets/5221068/fe5f3714-18e9-47c2-a30a-953a1dfad7b0" width="250" />

### Android 14
It currently seems to be impossible to select the correct folders for import on Android 14 even when resetting the files app. There are currently no known workarounds.

## Troubleshooting on Import

### Import does not complete

 If importing does not complete, please run the valkyrie.exe as Administrator (right click → Run As administrator).


### Import button not available

Valkyrie does not find the content for Descent / Mansions of Madness : import button is not available.

You get the message "Unable to Locate Road to Legend, install via Steam" or "Unable to Locate Mansions of Madness, install via Steam".

This can happen, and you are probably missing a key in the Windows Registry (or the value of this key is not valid).

You should follow those steps to fix the problem:
0) Make sure you have installed Descent / Mansions of madness in Steam (of course)
1) Create an empty valkyrie.txt file
2) Copy below content into the file:

```
Windows Registry Editor Version 5.00
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\Steam App 477200]
"InstallLocation"="D:\\Steam\\steamapps\\common\\Descent Road to Legend"
[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\Steam App 478980]
"InstallLocation"="D:\\Steam\\steamapps\\common\\Mansions of Madness"
```

3) Change the path in the text file, so it fits your steam / application installation
4) rename the file to .reg
5) Double click on it, and confirm you want to add those keys.
6) Restart Valkryie : you should now be able to import content button.