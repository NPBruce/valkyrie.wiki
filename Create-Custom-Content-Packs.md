# What are custom content packs?
Content creators can create scenarios that contain custom content such as new tiles and characters that are not included as normal content in Valkyrie.

Valkyrie allows to [create custom content packs](https://github.com/NPBruce/valkyrie/wiki/Content-Example). Those content packs can later be published on GitHub to be available in Valkyrie automatically.

Using this method Valkyrie can be expanded with other games as well (e.g. a [DooM 2016](https://github.com/Neuntoter82/Doom_2016_Mod/tree/main) custom content pack is already available).

# Custom content pack creation
To create a custom content you need to create some basic files and afterwards put them to a container file:

## manifest .ini file
First you need to define you content pack basic data in a file with format `.ini`.

```
[D1ED]
type=D2ECustom
defaultlanguage=English
image="contentpackicon.png"
version=1
name.English=D1ED
description.English=Descent 1st Edition tile pack. Right now this pack only contains a few tiles from 1st edition. My main goal will be to have all tiles from core game and expansions along with all tokens. This should allow for Descent 1st Edition maps to be recreated for 2nd edition.
```

## content pack icon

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

- **id**:  
  A unique identifier for the content pack.  
  Example:  
  `id=D1ED`

- **type**:  
  The type or category of the content pack.  
  Example:  
  `type=D2ECustom`

---

### `[ContentPackData]` Section

This section lists additional data files associated with the content pack.  
In this example, it references a single file:

- `tiles.ini`


## tiles.ini

## Images

## Final file structure for GitHub
The final file structure in GitHub needs to contain:
1. A `.ini` file with a unique name that is the same as the repositories name.
1. A `.valkyrieContentPack` file that contains all the content pack data.
1. A content pack image that is linked in `.ini` file from step 1.

![grafik](https://github.com/user-attachments/assets/946a4b04-12b5-4c20-8417-223d60d7e4f2)

