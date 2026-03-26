# How to Provide Logs for Bug Reports
When reporting a bug in Valkyrie, providing a **log file** is often critical for developers to understand what went wrong.
Starting with the latest version, you can easily export your logs directly from the game.
## Android Users
On Android, log files are retrieved via the "Share" feature.
1.  Open Valkyrie and recreate the bug if possible.
2.  Go to the **Options** menu.
1.  Click **Advanced options**.
3.  Click the **Export Log** button.
4.  Your phone's sharing menu will open. Select **Gmail** (to email yourself), **Google Drive**, or any file manager app to save the file.
5.  Attach the saved `session.log` file to your GitHub issue or bug report.
> **Note:** The log file is reset every time you restart the app. Please export the log **immediately** after the issue occurs, before closing the app fully.
## Desktop Users (Windows / macOS / Linux)
On PC/Mac, the logs are stored in a file on your computer.
1.  Open Valkyrie.
2.  Go to the **Options** menu.
1.  Click **Advanced options**.
3.  Click the **Export Log** button.
4.  A file explorer window will open showing the folder containing your log file.
    *   **Windows**: Look for `Player.log`.
    *   **macOS/Linux**: Look for `Player.log`.
5.  Drag and drop the `Player.log` file into your GitHub issue description to attach it.

## Windows ARM rendering issues
When running Valkyrie on Windows 11 ARM devices (Surface Pro 11th edition and Xiaomi Book S 12 for example), the UI text becomes severely misaligned. To fix this follow this manual:

1. Right-click on the shortcut that launches Valkyrie.
2. Choose Properties, then click on the Compatibility tab.
    a. If you want the settings to apply to all users of the computer, click on the "Change settings for all users" button at the bottom of the Compatibility properties page.
3. In the section for Windows on Arm, click on Change emulation settings button.
4. In the "For other problems with this program...", change "Default" to "Safe Emulation" from the dropdown list.
5. Click on OK, then OK to close.

## Log file path
If you are unable to access the Options menu (e.g., the game crashes on startup), please check you can find log files here:
Log files can be found at the following locations:

|Operating system|Log file folder|Log file path|
|--|--|--|
|Android|`/storage/emulated/0/Android/data/com.bruce.valkyrie/files`|`/storage/emulated/0/Android/data/com.bruce.valkyrie/files/session.log`|
|Linux|`~/.config/unity3d/NA/Valkyrie`|`~/.config/unity3d/NA/Valkyrie/Player.log`|
|Mac|`~/Library/Logs/NA/Valkyrie`|`~/Library/Logs/NA/Valkyrie/Player.log`|
|Windows|`%LOCALAPPDATA%Low\NA\Valkyrie`|`%LOCALAPPDATA%Low\NA\Valkyrie\Player.log`|

# Valkyrie data file path
The file path to the Valkyrie data folders can be found here for the different operating systems:

| Operating system | Valkyrie Folder |
| :--- | :--- |
| Android | `/storage/emulated/0/Valkyrie` |
| Linux | `~/.config/Valkyrie` |
| Mac | `~/.config/Valkyrie` |
| Windows | `%APPDATA%\Valkyrie` |

# Troubleshooting on Import

## Import does not complete

 If importing does not complete, please run the valkyrie.exe as Administrator (right click → Run As administrator).


## Import button not available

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