# Scenario publishing
Regarding information how to publish a new scenario as a creator please see [Quest Publishing](https://github.com/NPBruce/valkyrie/wiki/QuestPublish).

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

## Automatic manifest creation for Valkyrie application
After the manifest file has been updated a [GitHub action job](https://github.com/NPBruce/valkyrie-store/blob/master/.github/workflows/ManifestSync.yaml) will run on hourly basis to pick up the scenario data and import it into a manifest file that contains all necessary manifest data for each scenario. 

Instead of waiting for the next scheduled run you can also start the job manually by going [here](https://github.com/NPBruce/valkyrie-store/actions/workflows/ManifestSync.yaml)) and clicking `Run workflow`. Afterwards choose the branch you want to update the data for (normally this should always be `master`) and then select the GameMode (`D2E` for Descent or `MoM` for Mansions of Madness) you updated the manifest file for.

![grafik](https://github.com/user-attachments/assets/e181d3e0-7a6d-40a1-ac48-26773244861e)



The google script file is as follows (information taken from [this commit](https://github.com/NPBruce/valkyrie/commit/6154c04ea8c2da447cd3802685d030d28b50a7d0)):
- The Google script job will run every **60 minutes**
- Retry logic has been added (3 retries)
- Ignores comments while parsing ini
- Uses an OAUTH token to allow more requests on Github every hour (currently get 403 error - API rate limit exceeded). 

The google docs file that will then contain the imported data is as follows:

- For Descent 2nd edition update this manifest file: 
    - https://drive.google.com/open?id=1oa6NhKLUFn61RH1niPJzpFT4fG9iQFas
- For Mansions of Madness 2nd edition update this manifest file: 
    - https://drive.google.com/open?id=13JEtzRQ1LcCAAhKluxii0tgKDW71XODV

### Scenario format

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