# Scenario publishing
Regarding information how to publish a new scenario as a creator please see [Quest Publishing](https://github.com/NPBruce/valkyrie/wiki/QuestPublish).

# Scenario publishing administration
The following steps need to be executed by Valkyrie administrators in order to add a new scenario to the scenario list in Valkyrie.

## Manifest file update
Once a new scenario has been requested as GitHub issue a project member with `contributor` role needs to add the information in the repository [valkyrie-store](https://github.com/NPBruce/valkyrie-store):

- For Descent 2nd edition update this manifest file: 
    - https://github.com/NPBruce/valkyrie-store/blob/master/D2E/manifest.ini
- For Mansions of Madness 2nd edition update this manifest file: 
    - https://github.com/NPBruce/valkyrie-store/blob/master/MoM/manifest.ini

New scenario data needs to be added in the following format:

```
[{UniqueIdentifierForTheScenario}]
external=https://raw.githubusercontent.com/{UserOrOrganizationName}/{RepositoryName}/{BranchName}/{OptionalFolderPath}
```

- `{UniqueIdentifierForTheScenario}` => Ensure that the name set here is the name of the .valkyrie file from the scenario you want to add to (without .valkyrie file extension).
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

## Automatic manifest creation for Valkyrie application
After the manifest file has been updated a [GitHub action job](https://github.com/NPBruce/valkyrie-store/blob/master/.github/workflows/ManifestSync.yaml) will run on hourly basis to pick up the scenario data and import it into a manifest file that contains all necessary manifest data for each scenario. 

Instead of waiting for the next scheduled run you can also start the job manually by going to [Actions > Manifest Sync](https://github.com/NPBruce/valkyrie-store/actions/workflows/ManifestSync.yaml) and clicking `Run workflow`. Afterwards choose the branch you want to update the data for (normally this should always be `master`) and then select the GameMode (`D2E` for Descent or `MoM` for Mansions of Madness) you updated the manifest file for. The click `Run Workflow`.

![grafik](https://github.com/user-attachments/assets/c9e9367c-4ed0-42b0-b990-af717fe249ed)


- For Descent 2nd edition the combined manifest file is located here: 
    - https://github.com/NPBruce/valkyrie-store/blob/master/D2E/manifestDownload.ini
- For Mansions of Madness 2nd edition update this manifest file: 
    - https://github.com/NPBruce/valkyrie-store/blob/master/MoM/manifestDownload.ini

### Scenario format

The job will load manifest file data for each scenario. Afterwards the scenario data for one scenario data will look like this:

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