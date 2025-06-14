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
Optionally the build pipeline can also create a release for the build artifacts automatically. For more details how to do this see [this article](https://github.com/NPBruce/valkyrie/wiki/Developer-Guide#release).

# Build pipeline yml file
The `.yml` file that defines the build process can be found [here](https://github.com/NPBruce/valkyrie/blob/23ece396d31f074be9923a2be92b58f4f4354117/.github/workflows/build.yml).