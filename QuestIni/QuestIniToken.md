# Token\<name\>
Information on a token that exists on the map.  Villages, objectives and search tokens are all tokens.  Note that all tokens are hidden until revealed with an event.  Tokens work as events which is triggered when the token is selected.  Token events however have an additional button to cancel the event.

## Functional
### type
Type of token to display, default is 'TokenSearch'.  Options are from the included in the content packs.

### xposition
The position of the horizontal position of the token in squares.

### yposition
The position of the vertical position of the token in squares.

### rotation
The rotation of the token in degrees.

### customImage
Allows you to specify a custom image file (e.g. custom.png) located in your quest folder to be used for this token instead of the default type texture.

### tokenSize
Sets the size of the token. Default is `small`. Other options include `medium`, `large`, `huge`, and `Actual`. Setting it to `Actual` will use the actual size of the custom image based on the Pixels Per Square value of the game.

### clickeffect
When set to `false`, the token cannot be selected or interacted with. This is useful for using tokens purely as visual decorations. Default is `true`.

### display
See [[Event|QuestIniEvent]].

### buttons
The number of buttons to display (excluding cancel button).

### event\<num\>
See [[Event|QuestIniEvent]].

### buttoncolor\<num\>
See [[Event|QuestIniEvent]].

### quota
See [[Event|QuestIniEvent]].

### audio
See [[Event|QuestIniEvent]].

### music
See [[Event|QuestIniEvent]].

### maxhero
See [[Event|QuestIniEvent]].

### minhero
See [[Event|QuestIniEvent]].

### hero
See [[Event|QuestIniEvent]].

### add
See [[Event|QuestIniEvent]].

### remove
See [[Event|QuestIniEvent]].

### trigger
See [[Event|QuestIniEvent]].

### operations
See [[Event|QuestIniEvent]].

### randomevents
See [[Event|QuestIniEvent]].

### mincam
See [[Event|QuestIniEvent]].

### maxcam
See [[Event|QuestIniEvent]].

## Text
### \<sectionname\>.text
The text to be displayed when this token is selected.

```{rnd:hero}``` can be used to fill in a random hero name.  If used more than once in the same event the names will match.  This will change each time the token is selected.

```{var:<Var>}``` can be used to fill in a Var value.

```{c:<QItemComponent>}``` can be used to fill in the selected item name.

```{c:<SpawnComponent>}``` can be used to fill in the selected monster name.

```{c:<CustomMonsterComponent>}``` can be used to fill in the monster name.

```{c:<TileComponent>}``` can be used to fill in the tile name.

```{c:<EventComponent>}``` can be used to the selected hero (through manual selection or rnd:hero), only shows first hero.

[[This|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used as well as the symbols listed [[here|Special-Symbols]].

### \<sectionname\>.button\<num\>
See [[Event|QuestIniEvent]].  A cancel button will be added to the end of the list.

Back to [[QuestIniDetails]].