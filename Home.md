![Valkyrie](https://raw.githubusercontent.com/NPBruce/valkyrie/master/web/banner.png)

Valkyrie GM for Fantasy Flight Board Games

Includes editor for user built scenarios/quests.

[![][2]][1]

(https://github.com/NPBruce/valkyrie/releases/latest)

Requires the install of the FGG app related to the boardgame you want to play:
* **Descent: Journeys in the Dark (Second Edition)** requires the [Descent: Road to Legend app](http://store.steampowered.com/app/477200/).
* **Mansions of Madness Second Edition** requires the [Mansions of Madness app](http://store.steampowered.com/app/478980/).

## Windows
Copy the installation from the zip file into a folder like `C:\Program Files (x86)\valkyrie`. 

If you want to play Mansions Of Madness, you need the app version 1.3.5 from Steam or you can try the [latest prerelease of Valkyrie](https://github.com/NPBruce/valkyrie/releases/tag/prerelease%2F1.4%2Fv1.4.0b). First download the latest version (1.3.6). Then open the Steam Console (Copy `steam://nav/console` to your browsers adress bar and hit Enter) and paste in `download_depot 478980 478981 1649879936853175581` and hit Enter. After the download, the console will point you to the location, where your installation is stored. Delete the files in your current Mansions Of Madness installation (Usually `C:\Program Files (x86)\Steam\steamapps\common\Mansions of Madness`) and replace them with the files from the Steam Console.

The import might take a minute, so don't be too hasty. If importing does not complete, please run the valkyrie.exe as Administrator (right click → Run As administrator).

## Mac OS

If you want to play Mansions Of Madness, you need the app version 1.3.5 from Steam or you can try the [latest prerelease of Valkyrie](https://github.com/NPBruce/valkyrie/releases/tag/prerelease%2F1.4%2Fv1.4.0b). First download the latest version (1.3.6). Then open the Steam Console (Copy `steam://nav/console` to your browsers adress bar and hit Enter) and paste `download_depot 478980 478982 1383085296775849223` and hit Enter. After the download, the console will point you to the location, where your installation is stored. Delete the files in your current Mansions Of Madness installation and replace them with the files from the Steam Console.

Mac OS Gatekeeper must be disabled:

1. In the Finder, locate the app you want to open. Don’t use Launchpad to do this. Launchpad doesn’t allow you to access the shortcut menu.
1. Press the Control key and click the app icon, then choose Open from the shortcut menu.
1. Click Open.

The app is saved as an exception to your security settings, and you can open it in the future by double-clicking it just as you can any registered app.

If importing does not complete please attempt to run Valkyrie at elevated privileges.

## Linux

For Linux there is no automatic import either:

1. Copy content/\<type\>/ffg from another imported installation or
1. Run with -import \<location\> where \<location\> is Road to Legend or Mansions of Madness data

# See Also
[[Quest Creation Guide|QuestGuide]]

[[Roadmap|https://github.com/NPBruce/valkyrie/milestones]]

[[Valkyrie Development|DeveloperGuide]]

[1]: https://github.com/NPBruce/valkyrie/releases/latest
[2]: https://raw.githubusercontent.com/NPBruce/valkyrie/master/wiki/ButtonDownload.png (https://github.com/NPBruce/valkyrie/releases/latest)