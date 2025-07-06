[[QuestEditorGuide]]

# Spawn Selection

![](./Images/QuestEditorGuideSpawn1.png)

## Spawn

This is the component selector, pressing this will allow you to select, create and delete components.  See also [[QuestIniSpawn]].

![](./Images/QuestEditorGuideSpawn2.png)

## Name (Intro)

This is the component name, pressing this will allow you to select and create Monster groups.

## Rename

This button is for renaming the component.

## Position

Select this then select somewhere on the board to place the monster group.  If MPlaces are used, this is where the camera will move.

## Event

This takes you to a screen to edit the event properties of the monster group.

## Placement

This takes you to a screen to manage individual monster placement (see below).

## Unique (Normal)

Press this to make the group unique (has a highlight and 'Defeat Unique' option).

## Unique Title

This title will appear in the Info dialog for the group.  If it is blank "Master {type}" will be used.

## Unique Information

Information that will be displayed in the info screen.

## Types

A list of monster types to use.  The game will match the first in the list that is being used (ie: put expansion monsters first, then base game).  If none are present or matched traits will be used.  You must have at least one type or trait.

## Traits

A list of traits that the randomly selected monster type must match.  This is only used if no specified types are available.  It is recommended to use a size trait if you are using MPlaces.

### Prevent random monsters appear again as duplicate
To prevent that a monster group appears again when it is set as random monster group using traits you need to add the group types you would like to exclude using the **Types** definition.

See this example below from the Lair of the Wyrm campaign:

<img width="815" height="935" alt="Image" src="https://github.com/user-attachments/assets/c19210fa-3fe8-4d2b-8279-62393e2627d4" />

In this example the random monster will be off type `Hot` or `Cave` but it will not spawn any monster of the types above (including random types of other open groups that have spawned before.

## Trait pool

A list of traits that the randomly selected monster type must match one of.  This is only used if no specified types are available.  It is recommended to use a size trait if you are using MPlaces.

## Back

Return to last selected component.

# Monster Placement

![](./Images/QuestEditorGuideSpawn3.png)

This screen has lists of MPlaces which are used to individually place monsters.  If any MPlaces are present under the number of heroes that are in the game, then these will be used.  Otherwise a highlight will be provided at the Monster position.

## Back

Return to monster details.