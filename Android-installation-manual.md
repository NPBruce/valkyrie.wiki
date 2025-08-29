Valkyrie needs to import data from the official apps from Descent 2nd Edition and/or Mansions of Madness 2n Edition in order to run.

# Official app file data import
The import of files differs depending on the Android version you have on your device.

## Android 11 and higher
> If your Android tablet does only support 64-Bit apps Valkyrie is **currently not compatible**. In this case the following error message will appear:
`The application was not installed because it is incompatible with your tablet.`

For other devices:
On Android 11 and higher you can not import data from the official apps. Instead you need to copy the import data to Valkyrie manually.

1. Create a folder called `Valkyrie` in your Android device main folder using a File Explorer App (e.g. [Total Commander](https://play.google.com/store/apps/details?id=com.ghisler.android.TotalCommander&hl=de)).
![grafik](https://github.com/user-attachments/assets/c365c368-146f-4355-ad4c-ae49a0fff67d)
1. Stop the Valkyrie app if it has already been opened.
1. In the `Valkyrie` folder create another folder depending on the mode you want to play:
    - For Descent 2nd Edition create a folder called `D2E`.
    - For Mansions of Madness 2nd Edition create a folder called `MoM`.
1. Download the following files depending on the mode you want to use (Descent 2nd Edition and/or Mansions of Madness 2n Edition).
     - [Descent Import Files](https://drive.google.com/file/d/1HhGDV_X1FDf8zgaiL0gAQz9Yr48cHdOJ/view?usp=sharing)
     - [Mansions of Madness Import Files](https://drive.google.com/file/d/1Hd2V6JhsaDu8x-H8zWuJdob2LG9MCmM3/view?usp=sharing)
1. Use a File Explorer App on your Android device (e.g. [Total Commander](https://play.google.com/store/apps/details?id=com.ghisler.android.TotalCommander&hl=de)) and  to unpack the files and copy/move the unpacked folder `import` into the folder from step 3 above (`Valkyrie\D2E\import` or `Valkyrie\MoM\import`).
![grafik](https://github.com/user-attachments/assets/244570ee-4acc-42c7-93e4-4e9ee39330a0)
1. Start Valkyrie. You should be able to select a game mode (Descent 2nd Edition and/or Mansions of Madness 2nd Edition) and the button below the game mode name should show `Reimport content` (**do not press** `Reimport content`!). This indicates that the import was **successful**.
1. Select the game mode you added the import file for (Descent 2nd Edition and/or Mansions of Madness 2n Edition) which will then redirect you to the main menu.

![grafik](https://github.com/user-attachments/assets/d3498534-d51a-4f50-af6b-25dbefe5f458) ![grafik](https://github.com/user-attachments/assets/b8b74b15-770d-44db-9bf4-a1cef1d9d427)


## Android 10 or lower
On Android 10 or lower you can import data from the official apps:

1. Install the official app using the Google Play Store:
    - [Mansions Of Madness Second Edition](https://play.google.com/store/apps/details?id=com.fantasyflightgames.mom)
    - [Descent: Road to Legend](https://play.google.com/store/apps/details?id=com.fantasyflightgames.rtl)
1. In Valkyrie press the `Import` button for the application you want to import (Descent: Journeys in the Dark Second Edition or Mansions of Madness Second Edition). 
1. Select the pre-selected app folder in file picker screen. The import might take multiple minutes. After the import you are able to run the desired game type. If the import fails, make sure you have enough internal storage space available. Each game type  requires up to 500 MB. To be extra sure, have 1 GB of free space available.
1. Afterwards you should be redirected to Game Mode menu again and the button should now say `Reimport content`.
1. Select the game mode you did the import for (Descent 2nd Edition and/or Mansions of Madness 2n Edition) which will then redirect you to the main menu.

# Troubleshooting
In case of any problems (e.g. black screen on startup) please check <a href="https://github.com/NPBruce/valkyrie/wiki/Troubleshooting#blackscreen-on-startup-android">troubleshooting</a>.