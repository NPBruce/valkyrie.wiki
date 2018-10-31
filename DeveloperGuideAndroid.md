See also: [[DeveloperGuide]]

# Development Environment

## Android SDK

1. To develop apps, you need the Android SDK. Just install and update [Android Studio](https://developer.android.com/studio/index.html).
1. Press <kbd>Windows</kbd> + <kbd>R</kbd> and type in `control sysdm.cpl` and press <kbd>Enter</kbd>. 
    1. Goto Advanced → Environment Variables. 
    1. Under the System Variables add an entry named `ANDROID_SDK_ROOT` with the value `%LOCALAPPDATA%\Android\sdk`. 
    1. Modify the System Variable named `PATH` and add the path `%ANDROID_SDK_ROOT%\platform-tools` and `%ANDROID_SDK_ROOT%\tools` (remember to separate the paths with a semicolon ";" on Windows 7 or below. Windows 10 will show you a list, no manual separation needed).
1. Press <kbd>Windows</kbd> + <kbd>R</kbd> type in `cmd ` and press <kbd>Enter</kbd>. Type in `adb version` and press <kbd>Enter</kbd>. The command should succeed and display the ADB version.
1. [Activate the Developer Options](https://www.greenbot.com/article/2457986/android/how-to-enable-developer-options-on-your-android-phone-or-tablet.html) on your Android device by entering Settings → About Device → Build number → Tap it 10 times. You will then find a new entry Settings → Developer Options on your device. Inside activate Android (USB) Debugging.
1. Connect your device to your computer via USB.
1. Press <kbd>Windows</kbd> + <kbd>R</kbd> type in `cmd ` and press <kbd>Enter</kbd>. Type in `adb devices` and press <kbd>Enter</kbd>. You should see your device listed in the returned command result.
1. Open Unity and load the Valkyrie project. Goto File → Build Settings, select "Android", press "Switch Platform" and press "Build and Run". A popup may appear on your Android device (depending on the Android version), asking for permission to push apps from your PC via ADB. Allow it.
1. To see your console debug output press <kbd>Windows</kbd> + <kbd>R</kbd>. 
    1. Type in `cmd ` and press <kbd>Enter</kbd>. Type in `monitor` and press <kbd>Enter</kbd>. 
    1. Look at the logcat tab for the logs.
    1. You may add a filter for the Application Name `com.bruce.valkyrie` to only see the debug messages of the valkyrie app.
    1. You can add a log output by using `ValkyrieDebug.Log("Hallo World");` inside the source.
1. If you have no Android device or you want to test on different Android versions, you can [use Android Studio to setup an emulator](https://developer.android.com/studio/run/managing-avds.html).

## Release
To build a release APK it should be signed. This is done automatically using the `build.bat` in the projects root dir. The process involves `jarsigner.exe`, which will use the `user.keystore` (keystore password: valkyrie, keypair password: valkyrie) from the JDK and the `zipalign.exe` from the Android build tools.

## Screenshots

Screenshots can be made by holding <kbd>Vol-</kbd> + <kbd>Power</kbd>. Some devices need <kbd>Home</kbd> + <kbd>Power</kbd> for it to work.