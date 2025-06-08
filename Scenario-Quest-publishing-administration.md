# Scenario publishing
Regarding information how to publish a new scenario as a creator please see [Quest Publishing](https://github.com/NPBruce/valkyrie/wiki/QuestPublish)

# Scenario publishing administration
The following steps need to be executed by Valkyrie administrators in order to add a new scenario to the scenario list in Valkyrie.

## Manifest file update
Once a new scenario has been requested as GitHub issue a project member with `contributor` role needs to add the information in the following repository:

- For Descent 2nd edition update this manifest file: 
    - https://github.com/NPBruce/valkyrie-store/blob/master/D2E/manifest.ini
- For Mansions of Madness 2nd edition update this manifest file: 
    - https://github.com/NPBruce/valkyrie-store/blob/master/MoM/manifest.ini

```
[{UniqueIdentifierForTheScenario}]
external=https://raw.githubusercontent.com/{UserOrOrganizationName}/{RepositoryName}/{BranchName}/{OptionalFolderPath}
```

- `{UniqueIdentifierForTheScenario}` =>
- `{UserOrOrganizationName}` => Enter the name of the User or Organization the GitHub repository is located in.
- `{RepositoryName}` => Enter the name of the repository the scenario is located in.
- `{BranchName}` => Enter the name of the branch the scenario data should be loaded from (in most cases this will be `master` or `main`).
- `{OptionalFolderPath}` => In some cases the scenario data might be located in some subfolders in the repository. In this case you need to add this path as well.

Examples: 
Direct scenario path without subfolders:

```
[DisturbanceAtTheDocks]
external=https://raw.githubusercontent.com/antontimmermans/MOMDATD/master/
```

Scenario path with subfolders:

```
[Demo]
external=https://raw.githubusercontent.com/NPBruce/valkyrie-store/master/MoM/Demo/
```

## Google docs file generation
After the manifest file has been updated a google script job will run on hourly basis to pick up the scenario data and import it into a google docs file. Google docs has been choosen as data storage because of GitHub limitations [regarding data uploads and downloads](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github#repository-size-limits) per month.

- The google script source code can be found here (main logic is in `GoogleScenariosGrabber.gs`): 
    - https://github.com/NPBruce/valkyrie/tree/master/unity/Assets/Resources/ExternalScripts
- The google script is executed and the files are hosted by the following Google account: `valkyrieboardgameapp@gmail.com`

The google script file is as follows (information taken from [this commit](https://github.com/NPBruce/valkyrie/commit/6154c04ea8c2da447cd3802685d030d28b50a7d0)):
- Google script will run every **60 minutes**
- manage download timeout with 3 retries
- removing ".valkyrie" from the ini section
- also manage download timeout with 3 retries for main manifest
- ignore comments while parsing ini, and improving logs
- Add an OAUTH token to allow more requests on Github every hour (currently get 403 error - API rate limit exceeded)
Token is not saved here for obvious security reason
- Add a small timer, to be nicer with Github server
- Improve error management
- support scenario saved in branch and not master (update regex)
-fix regression : make sure to update the quest description in
 local manifest.ini
- get latest commit date in google script

The google docs file that will then contain the imported data is as follows:

- For Descent 2nd edition update this manifest file: 
    - https://drive.google.com/open?id=13JEtzRQ1LcCAAhKluxii0tgKDW71XODV
- For Mansions of Madness 2nd edition update this manifest file: 
    - https://drive.google.com/open?id=1oa6NhKLUFn61RH1niPJzpFT4fG9iQFas

The script will load manifest file data for each scenario. Afterwards the scenario data for one scenario data will look like this:

```
[Demo]
format=10
hidden=False
type=MoM
defaultlanguage=English
minhero=1
maxhero=4
difficulty=0.8
lengthmin=120
lengthmax=150
image=logo.png
version=E5-68-84-43-21-5C-18-28-08-F0-44-97-1B-FB-52-C5-4D-4F-A9-A5-03-CC-DF-DB-8C-95-CE-4C-66-DB-67-8E
name.English=Valkyrie Examples and Demos
description.English=This scenario contains editor examples and demos to show off new features of Valkyrie for scenario developers.  The examples here compliment the tutorials on the Valkyrie wiki.\n\nThis will have new examples and demos added as they are created, so check back for updates.  Each example and demo can be copied in the editor to see how things are done.
authors.English=<b>[b]Authors[/b]</b>\nBruce\nLordPyrex
url=https://raw.githubusercontent.com/NPBruce/valkyrie-store/master/MoM/Demo/
latest_update=2019-08-08T08:37:56Z
```

The data from those files will loaded by the Valkyrie application every time it is started.