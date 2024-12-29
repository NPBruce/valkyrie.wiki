# Build pipeline
You can create installation files for all different operating systems locally on your computer using the [build.bat](https://github.com/NPBruce/valkyrie/wiki/Developer-Guide#visual-studio) file or instead you can also run it using a GitHub action.

# How to run the Build-GitHub action
As a project contributor go to [this page](https://github.com/NPBruce/valkyrie/actions/workflows/build.yml) and hit `Run workflow` button. Afterwards select the branch you want to build for and click `Run workflow` (green button).

![Run workflow button](https://github.com/NPBruce/valkyrie/assets/58113888/7a91cc4f-7720-49ca-a525-4d94a767dbdb)

The pipeline usually needs about **30 minutes to finish**.

Once the pipeline has finished you can find the installation files in the artifact section of your run:

![Artifcats](https://github.com/NPBruce/valkyrie/assets/58113888/15d04499-ebdf-42b5-8d9b-611d0a2704dd)


# Build pipeline yml file
The `.yml` file that defines the build process can be found [here](https://github.com/NPBruce/valkyrie/blob/23ece396d31f074be9923a2be92b58f4f4354117/.github/workflows/build.yml).

# Action description

This build.yml file is a GitHub Actions workflow configuration for building "Valkyrie". Here's a detailed breakdown of what each part of the file does:

### Workflow Metadata
```github-actions-workflow
name: Build
run-name: Valkyrie build triggered by ${{ github.actor }}
```
- **name**: The name of the workflow is "Build".
- **run-name**: The name of the workflow run, which includes the GitHub username of the actor who triggered the workflow.

### Trigger
```github-actions-workflow
on: [workflow_dispatch]
```
- **on**: Specifies that the workflow can be manually triggered using the "workflow_dispatch" event.

### Jobs
```github-actions-workflow
jobs:
  Build:
    runs-on: windows-latest
    steps:
```
- **jobs**: Defines the jobs that will run as part of this workflow.
- **Build**: The name of the job.
- **runs-on**: Specifies that the job will run on a Windows environment (`windows-latest`).

### Steps
The `steps` section defines a series of actions that will be executed sequentially as part of the "Build" job.

#### Checkout Repository
```github-actions-workflow
- uses: actions/checkout@v4
```
- **uses**: This step uses the `actions/checkout` action to check out the repository's code.

#### Get Version
```github-actions-workflow
- name: Get version
  run: echo "Build_Version=${${{ github.workspace }}/unity/Assets/Resources/version.txt}" | Out-File -FilePath $env:GITHUB_ENV -Append
```
- **name**: The name of the step is "Get version".
- **run**: This command reads the version from a file located at `${{ github.workspace }}/unity/Assets/Resources/version.txt` and stores it in an environment variable `Build_Version` for later use.

#### Set up JDK 8
```github-actions-workflow
- name: Set up JDK 8
  uses: actions/setup-java@v3
  with:
    java-version: '8'
    distribution: 'corretto'
```
- **name**: The name of the step is "Set up JDK 8".
- **uses**: This step uses the `actions/setup-java` action to set up Java Development Kit (JDK) version 8 with the Corretto distribution.

#### Add msbuild to PATH
```github-actions-workflow
- name: Add msbuild to PATH
  uses: microsoft/setup-msbuild@v1.1
```
- **name**: The name of the step is "Add msbuild to PATH".
- **uses**: This step uses the `microsoft/setup-msbuild` action to add MSBuild to the system PATH.

#### Setup Unity and Modules
These steps set up Unity and install various modules required for the build.

##### Setup Unity and Linux Module
```github-actions-workflow
- name: Setup Unity and Linux Module
  uses: kuler90/setup-unity@v1.1.0
  with:
    unity-version: 2018.4.20f1
    unity-modules: "linux"
    install-path: "C:/Program Files"
```
- **name**: The name of the step is "Setup Unity and Linux Module".
- **uses**: This step uses the `kuler90/setup-unity` action to set up Unity version 2018.4.20f1 and install the Linux module.

##### Setup Unity Mac Module
```github-actions-workflow
- name: Setup Unity Mac Module
  uses: kuler90/setup-unity@v1.1.0
  with:
    unity-version: 2018.4.20f1
    unity-modules: "mac-mono"
    install-path: "C:/Program Files"
```
- **name**: The name of the step is "Setup Unity Mac Module".
- **uses**: This step uses the `kuler90/setup-unity` action to set up Unity version 2018.4.20f1 and install the Mac module.

##### Setup Unity Android Module
```github-actions-workflow
- name: Setup Unity Android Module
  uses: kuler90/setup-unity@v1.1.0
  with:
    unity-version: 2018.4.20f1
    unity-modules: "android"
    install-path: "C:/Program Files"
```
- **name**: The name of the step is "Setup Unity Android Module".
- **uses**: This step uses the `kuler90/setup-unity` action to set up Unity version 2018.4.20f1 and install the Android module.

##### Setup Unity IOS Module
```github-actions-workflow
- name: Setup Unity IOS Module
  uses: kuler90/setup-unity@v1.1.0
  with:
    unity-version: 2018.4.20f1
    unity-modules: "ios"
    install-path: "C:/Program Files"
```
- **name**: The name of the step is "Setup Unity IOS Module".
- **uses**: This step uses the `kuler90/setup-unity` action to set up Unity version 2018.4.20f1 and install the iOS module.