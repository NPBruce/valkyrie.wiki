# What are custom content packs / community content packs?
Content creators can create scenarios that contain custom content such as new tiles and characters that are not included as default content in Valkyrie.

These content packs can be created for Descent 2nd Edition and Mansions of Madness 2nd Edition.

Valkyrie allows to [create custom content packs](https://github.com/NPBruce/valkyrie/wiki/Content-Example). Those content packs can later be published on GitHub to be available in Valkyrie automatically.

Using this method Valkyrie can be expanded with other games as well as long as they are based on similar systems as Descent 2nd Edition and Mansions of Madness (e.g. a [DOOM: The Board Game](https://boardgamegeek.com/boardgame/205317/doom-the-board-game) mod is already available as [custom content pack](https://github.com/Neuntoter82/Doom_2016_Mod/tree/main)).

## How to enable custom content and use them in your scenarios
To enable custom content packs you need to download them (`Select content` > `DOWNLOAD CONTENT`) and then enable them in `Select content` section of Valkyrie (`Select content` > `Community Content Packs`). Afterwards you can normally use them in your scenarios as expansion content and set them as required expansion.

![CustomContentPacks](https://github.com/user-attachments/assets/75595a89-55d3-4315-a35e-65432fe09b12)


# Custom content pack creation
To create a custom content you need to create some basic files and afterwards put them to a container file:

## manifest .ini file
First you need to define you content pack basic data in a file with format `.ini`. This file is structured as a standard INI configuration file, using sections and key-value pairs to define metadata for a content pack.

Define an ID for your content pack that is not yet used by any other content packs. See list of available content packs here. Check the names in brackets (e.g. `[Name]`):
- For Descent 2nd Edition: https://github.com/NPBruce/valkyrie-store/blob/master/D2E/contentPacksManifest.ini
- For Mansions of Madness: https://github.com/NPBruce/valkyrie-store/blob/master/MoM/contentPacksManifest.ini

This Id is then used in your manifest file later.

### Example
```
[D1ED]
type=D2ECustom
defaultlanguage=English
image="contentpackimage.png"
icon="contentpackicon.png"
version=1
name.English=D1ED
description.English=Descent 1st Edition tile pack. Right now this pack only contains a few tiles from 1st edition. My main goal will be to have all tiles from core game and expansions along with all tokens. This should allow for Descent 1st Edition maps to be recreated for 2nd edition.
```

### Structure Breakdown

- **Section Header**  
  `[ContentPackId]`  
  The section name (inside square brackets) represents the unique identifier for the content pack. Replace `ContentPackId` with your actual content pack ID.

- **Key-Value Pairs**  
Each line under the section header defines a property of the content pack:
  - `type`: Specifies the type of content pack. Possible values are `D2ECustom` or `MoMCustom`.
  - `defaultlanguage`: Sets the default language for the content pack (e.g., `English`).
  - `image`: Path to the image representing the content pack (e.g., `contentpackimage.png`) in content selection screen.
  - `icon` : Icon shown in Quest selection screen when the custom content pack set as required pack for a scenario.
  - `version`: The version number of the content pack. If it gets updated a the "new version"-icon will be shown in `Select content` > `DOWNLOAD CONTENT`. Since custom content packs can not be published from within Valkyrie you will need to manually update this version number if your content pack has been updated and you want user to see that the new version is available.
  - `name.English`: The name of the content pack in English. You can add other language names with similar formatting e.g. `name.Spanish`. Available languages of Valkyrie can be found [here](https://github.com/NPBruce/valkyrie/tree/master/unity/Assets/StreamingAssets/text) (language names before `.txt` file endings).
  - `description.English`: The description of the content pack in English.

## content pack image
Create an image that will be used as image for your Content Pack in Valkyrie (`Select content` > `Community Content Packs` and `Select content` > `DOWNLOAD CONTENT`). Ensure the image file is not to big to prevent rendering issues in Valkyrie.

![grafik](https://github.com/user-attachments/assets/ebe2f991-09bd-4d8a-b379-97a493890e1d)

## content_pack.ini
The `content_pack.ini` file is organized using standard INI file conventions, with sections and key-value pairs. Here’s a breakdown of its structure:

### Example content

```
[ContentPack]
name=Descent: Journeys in the Dark 1st Edition- Tile Pack
description=Descent: Journeys in the Dark 1st Edition Tiles
image="img/D1E"
id=D1ED
type=D2ECustom

[ContentPackData]
tiles.ini
```

### `[ContentPack]` Section

This section contains metadata about the content pack:

- **name**:  
  The display name of the content pack.  
  Example:  
  `name=Descent: Journeys in the Dark 1st Edition- Tile Pack`

- **description**:  
  A brief description of the content pack.  
  Example:  
  `description=Descent: Journeys in the Dark 1st Edition Tiles`

- **image**:  
  Path to an image representing the content pack.
  Example:  
  `image="img/D1E"`

- **icon**:
  Path to an image representing the content pack icon. This image will be used as the pack's icon in the scenario selection screen if it is listed as a required expansion for a scenario. To ensure a good display, the image should ideally have a resolution of 30x30 pixels and have a transparent background.
  Example:  
  `icon="img/ContentPackIcon"`

- **id**:  
  A unique identifier for the content pack. **Important:** This needs to be the **same identifier** you defined in manifest file above.
  Example:  
  `id=D1ED`

- **type**:  
  The type or category of the content pack. Possible values are `D2ECustom` and `MoMCustom`.
  Example:  
  `type=D2ECustom`

### `[ContentPackData]` Section

This section lists additional data files associated with the content pack.  
In this example, it references a single file. See section .ini files below for more information.

- `tiles.ini`

## .ini files
Next you need to create some .ini files that contain the main content of your content pack. These define the main structure of your content including links to images to render the content.

Each .ini file contains a definition of content. E.g. the content of a `tiles.ini` file could look like this:
```
[TileSideD1CRN]
name="D1CRN"
top=40
left=46
pps=104
image="img/Crn"

[TileSideD1X]
name="X"
top=300
left=300
pps=104
image="img/X"
```

The .ini files have to be structured the same as the default content packs. You can find example of the default content packs here:
- For Descent 2nd Edition: https://github.com/NPBruce/valkyrie/tree/master/unity/Assets/StreamingAssets/content/D2E
- For Mansions of Madness: https://github.com/NPBruce/valkyrie/tree/master/unity/Assets/StreamingAssets/content/MoM

File examples for content could be:
- For Descent 2nd Edition:
   - activations.ini
   - heroes.ini
   - tokens.ini
   - monsters.ini

- For Mansions of Madness:
   - investigators.ini
   - items.ini
   - monsters.ini
   - tiles.ini
   - tokens.ini
   - tokens_items.ini
   - tokens_monsters.ini

#### Unique object names
Please keep in mind that the names for the objects you create need to be unique to be used in Valkyrie. Therefore since Descent and Mansions of Madness already contain some existing hero, monster, tiles etc. you can not re-use those. 

E.g. a tile that is already used in Descent is:
``
[TileSide25A]
name="25A"
top=210
left=420
image="{import}/img/025A"
traits=outside
reverse=TileSide25B
``

Therefore you can not use a tile with this name in your content pack again. If in doubt add the name of your expansion in the object name e.g.
``
[TileMyContentPackSide25A]
name="MyContentPack25A"
top=210
left=420
image="{import}/img/MyContentPack025A"
traits=outside
reverse=TileMyContentPackSide25B
``

### Tiles and tile size
Regarding definition of the correct size of a tile you need to ensure the attribute `pps` is set correctly. This attribute is pixels per square. Squares are D2E squares, there are **3.5** squares in a short MoM tile side. In short, set the `pps` number to the number of pixels on the short side **/3.5**

```
[TileSideD1X]
name="X"
top=300
left=300
pps=104
image="img/X"
```

Also keep in mind that if the tiles need to be printed you need to provide the users a way to download those (e.g. a PDF file that you link somewhere on BoardGameGeek or in your GitHub repository in an extra folder).

## Images
If you linked any images (only `.png` is allowed as file format) in your .ini files you need to put them a the same folder (or better in a subfolder called `img`) with correct path.

E.g. in a `tiles.ini` file we have created a tile that links to an image `Crn.png` the image needs to be located in subfolder `img` that is located in the same folder as the `tiles.ini` file.

```
[TileSideD1CRN]
name="D1CRN"
top=40
left=46
pps=104
image="img/Crn"
```

![grafik](https://github.com/user-attachments/assets/18fd3059-887b-4774-ad65-2d038d89441f)

![grafik](https://github.com/user-attachments/assets/a1d5e100-7d27-4420-9b91-aab7567e8648)

## Containerize all your files as .valkyrieContentPack
After all your "manifest .ini"-file, other `.ini`-files and images are ready you need to pack them as a `.zip` using a packing tool (e.g. https://www.7-zip.org/). **Ensure the file extension is .zip not .7zip or any other container format!** After the file has been packed rename the `.zip` file extension to `.valkyrieContentPack`.

![grafik](https://github.com/user-attachments/assets/3c12f3e7-762b-4bf7-9a00-6050853f5afc)

## Test the content pack locally
When content pack is packed and ready you can test by placing it in the following folder depending on your operating system:

| Platform  | Example Path |
|--|--|
| Windows | `%USERPROFILE%\AppData\Roaming\Valkyrie\Download\ContentPacks`<br>*(e.g., `C:\Users\John\AppData\Roaming\Valkyrie\Download\ContentPacks`)* 
| Linux   | `~/.config/Valkyrie/Download/ContentPacks` 
| macOS   | `~/Library/Application Support/Valkyrie/Download/ContentPacks` 
| Android | `/storage/emulated/0/Android/data/com.valkyrie/files/Download/ContentPacks` *(may vary depending on app storage location)* 

Create a file called `manifest.ini` in the same folder (if it does not exist yet) and add the content of your content pack definition data to the file. Ensure to replace [ContentPack] with a unique name (e.g. `DescentFirstEditionTiles`)  E.g. it could look like this afterwards:

```
[DescentFirstEditionTiles]
name=Descent: Journeys in the Dark 1st Edition- Tile Pack
description=Descent: Journeys in the Dark 1st Edition Tiles
image="img/D1E"
id=D1ED
type=D2ECustom
```

<img alt="customContentPackLocalExample" src="https://github.com/user-attachments/assets/d75ed4a4-d78e-4736-a717-e7c759538de7" />

## Upload content pack data to GitHub
The final file structure that you need to upload to a new GitHub repository will look like this:
1. A `.ini` file with a unique name that is the same as the repositories name.
1. A `.valkyrieContentPack` file that contains all the content pack data.
1. A content pack image that is linked in `.ini` file from step 1.

![grafik](https://github.com/user-attachments/assets/946a4b04-12b5-4c20-8417-223d60d7e4f2)

### Example
An example for an easily structured custom content pack  for Descent 2nd Editon can be found here:
https://github.com/Quantumrunner/ValkyrieContentPackExample/tree/main

The example contains one example object for each possible type for Descent 2nd Edition.

There are no examples for Mansions of Madness yet.

## Request the content pack to be added to the app
Afterwards to make the content pack available for all Valkyrie users you need to create a new issue by using [this issue template](https://github.com/NPBruce/valkyrie/issues/new?template=new-contentpack.md).

Ensure to add some basic information to include the github url of your content pack from the step before.