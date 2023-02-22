## Blackscreen on startup (Android)
Due to security restrictions Valkyrie is currently only supported for **Android 12** or lower. For **Android 11 and 12** you need to give the app permission `Install unkown apps` in Android settings. See [this](https://github.com/NPBruce/valkyrie/wiki#support-for-android-11-and-later-versions) manual for details.



For all later versions (**Android 13** and above) the app will be stuck with one of the following issues (**there is currently no workaround for this.**):
- only show a black screen on startup.
- The app loads fine and reaches main menu fine but it is unable locate the Descent/MoM app content, displaying `Unable to locate Road to Legend`/`Unable to locate Mansions of Madness`. This happens because the Valkyrie app is not allowed to access the folder for the Descent / MoM app anymore. The issue is described more in detail in [this](https://blog.esper.io/android-dessert-bites-28-file-manager-loophole-closed-73891524/) article.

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
