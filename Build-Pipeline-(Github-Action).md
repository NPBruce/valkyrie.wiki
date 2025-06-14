# Build pipeline
You can create installation files for all different operating systems locally on your computer using the [build.bat](https://github.com/NPBruce/valkyrie/wiki/Developer-Guide#visual-studio) file or instead you can also run it using a GitHub action.

# How to run the Build-GitHub action
As a project contributor go to [this page](https://github.com/NPBruce/valkyrie/actions/workflows/build.yml) and hit `Run workflow` button. Afterwards select the branch you want to build for and click `Run workflow` (green button).

![Run workflow button](https://github.com/NPBruce/valkyrie/assets/58113888/7a91cc4f-7720-49ca-a525-4d94a767dbdb)

The pipeline usually needs about **30 minutes to finish**. Main reason why it is so slow is that one action is necessary to cleanup old android versions using PowerShell by using [Get-ChildItem](https://stackoverflow.com/questions/72193074/powershell-slowness-in-get-childitem-directory-recurse-when-there-are-lots) command.

## Known issues

### Unity activation step fails
Sometimes step fails with errors:

`TypeError: Cannot read property &#39;sessionState&#39; of undefined`
or
`Looks like something broke!`

In this case please ensure that the [GitHub secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) set for this action are still correct:
1. Signin to the unity account specified in secret `UNITY_USERNAME`.
2. Check MFA settings for the Unity as defined in the [action manual](https://github.com/kuler90/activate-unity?tab=readme-ov-file#how-to-obtain-authenticator-key) and check if the value for the secret `UNITY_AUTHENTICATOR_KEY` is set correctly.
3. Check if secret `UNITY_PASSWORD` is set correctly.
4. Once secrets have been updated re-run the action.

# Pipeline logic

## Artifacts

Once the pipeline has finished you can find the installation files in the artifact section of your run:

![Artifcats](https://github.com/NPBruce/valkyrie/assets/58113888/15d04499-ebdf-42b5-8d9b-611d0a2704dd)

## Create new release
To create a release after a successful build you can check [this article](https://github.com/NPBruce/valkyrie/wiki/Developer-Guide#release).

# Build pipeline yml file
The `.yml` file that defines the build process can be found [here](https://github.com/NPBruce/valkyrie/blob/23ece396d31f074be9923a2be92b58f4f4354117/.github/workflows/build.yml).

# Action step description

This build.yml file is a GitHub Actions workflow configuration for building "Valkyrie". Here's a detailed breakdown of what each part of the file does:

1. **Checkout Repository**: Uses the actions/checkout action to pull the repository's source code.
1. **Extract Build Version**: Reads the version of the build from a file located in unity/Assets/Resources/version.txt and stores it in the Build_Version environment variable for later use.
1. **Set Up Java Development Kit (JDK)**: Installs JDK 8 using the actions/setup-java action with the Corretto distribution.
1. **Add MSBuild**: Adds MSBuild to the system PATH using the microsoft/setup-msbuild action, which is essential for building Windows projects.
1. **Install Unity and Modules**: Installs Unity version 2018.4.20f1 along with modules required for building applications on Linux, macOS, Android, and iOS using the kuler90/setup-unity action. Unity is later renamed to a location expected by the build script.
1. **Unity Activation**: Activates Unity using credentials stored in GitHub Secrets (e.g., username, password, and an authenticator key).
1. **Clean Android SDK**: Removes unnecessary Android SDK build tools and platform versions, retaining only specific versions required for the build.
1. **Run Build Script**: Executes a batch script (build.bat) to compile the project. 
    - :warning: This is the most complex and important step in the pipeline. If something goes wrong have a look at the [build.bat](https://github.com/NPBruce/valkyrie/blob/23ece396d31f074be9923a2be92b58f4f4354117/build.bat) file and try to understand in which step it fails.
1. **Log Archiving**: Archives build logs for different platforms (Windows, macOS, Linux, Android) as artifacts for debugging and reference.
1. **Build Output Archiving**: Archives build outputs (e.g., executables, compressed archives, and installation files) for various platforms, naming them appropriately based on the Build_Version.

## Detailed step description
### 1. **Check Out Repository**
- **Action**: `actions/checkout@v4`
- **Purpose**: Retrieves the source code from the repository to the workflow environment.

### 2. **Get Build Version**
- **Command**:
  ```bash
  echo "Build_Version=${${{ github.workspace }}/unity/Assets/Resources/version.txt}" | Out-File -FilePath $env:GITHUB_ENV -Append
  ```
- **Purpose**:
  - Reads the `version.txt` file from `unity/Assets/Resources/`.
  - Stores the build version in the `Build_Version` environment variable for consistent artifact naming.
- **Output**: Adds `Build_Version` to the GitHub environment variables.

### 3. **Set Up JDK 8**
- **Action**: `actions/setup-java@v3`
- **Configuration**:
  - `java-version: '8'`
  - `distribution: 'corretto'`
- **Purpose**: Installs JDK 8, required for Unity's Android build pipeline.

### 4. **Add MSBuild to PATH**
- **Action**: `microsoft/setup-msbuild@v1.1`
- **Purpose**: Adds MSBuild to the system PATH, ensuring it is available for building Windows projects.

### 5. **Install Unity and Modules**
- **Action**: `kuler90/setup-unity@v1.1.0`
- **Configurations**:
  - Installs Unity version `2018.4.20f1`.
  - Modules:
    - **Linux Module**: `linux`
    - **Mac Module**: `mac-mono`
    - **Android Module**: `android`
    - **iOS Module**: `ios`
  - Installation Path: `C:/Program Files`
- **Purpose**: Sets up Unity for building applications on all supported platforms.

### 6. **Activate Unity**
- **Action**: `kuler90/activate-unity@v1`
- **Configurations**:
  - `unity-username`: (from GitHub Secrets)
  - `unity-password`: (from GitHub Secrets)
  - `unity-authenticator-key`: (from GitHub Secrets)
- **Purpose**: Activates Unity using credentials stored in GitHub Secrets, enabling a valid license checkout.

#### Repository secrets
This step uses repository secrets to hand over the credential data. If there is problems with this step (e.g. HTTP 403) please contact the repostory owner Bruce in the Valkyrie Discord (channel `#app-development`).

![grafik](https://github.com/user-attachments/assets/9cef11a5-65b8-46de-a553-f93fa21ca084)

### 7. **Adjust Unity Installation Path**
- **Command**:
  ```bash
  Rename-Item "C:/Program Files/2018.4.20f1" Unity
  ```
- **Purpose**: Renames Unity's installation directory to match the expected path for the custom build script.

### 8. **Clean Android SDK**
- **Commands**:
  - Remove unused Android SDK build tools:
    ```bash
    Get-ChildItem -Path "C:/Android/android-sdk/build-tools" -Exclude 28.0.3,29.0.2 | Remove-Item -Recurse -Force
    ```
  - Remove unused Android SDK platforms:
    ```bash
    Get-ChildItem -Path "C:/Android/android-sdk/platforms" -Exclude android-29 | Remove-Item -Recurse -Force
    ```
- **Purpose**: Cleans up pre-installed Android SDK components to retain only necessary versions.

### 9. **Run Build Script**
- **Command**:
  ```bash
  ${{ github.workspace }}/build.bat
  ```
- **Purpose**: Executes the custom batch script to compile the Unity project for all configured platforms.

#### Step details
This step runs the [build.bat](https://github.com/NPBruce/valkyrie/blob/23ece396d31f074be9923a2be92b58f4f4354117/build.bat) file. If anything went wrong in the previous steps (e.g. a system variable has not been set successfully) the script will fail.

### 10. **Archive Build Logs**
- **Action**: `actions/upload-artifact@v3`
- **Configuration**:
  - Uploads logs for each platform:
    - Windows: `Editor_valkyrie-windows.log`
    - macOS: `Editor_valkyrie-macos.log`
    - Linux: `Editor_valkyrie-linux.log`
    - Android: `Editor_valkyrie-android.log`
  - **Purpose**: Stores build logs as artifacts for later debugging and review.

### 11. **Archive Build Outputs**
- **Action**: `actions/upload-artifact@v3`
- **Configurations**:
  - Windows:
    - `.zip`: `valkyrie-windows-${{ env.Build_Version }}.zip`
    - `.7z`: `valkyrie-windows-${{ env.Build_Version }}.7z`
    - `.exe`: `valkyrie-windows-${{ env.Build_Version }}.exe`
  - macOS: `valkyrie-macos-${{ env.Build_Version }}.tar.gz`
  - Linux: `valkyrie-linux-${{ env.Build_Version }}.tar.gz`
  - Android: `Valkyrie-android-${{ env.Build_Version }}.apk`
- **Purpose**: Archives build outputs for all platforms and uploads them as artifacts.