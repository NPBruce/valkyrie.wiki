# Door\<name\>
Information on a door that exists on the map.  Note that MoM explore tokens are Tokens are not Doors.  All doors are hidden until revealed with an event.  Doors work as events which are triggered when the door is selected.  Door events however have an additional button to cancel the event.

If a door has no nextevents that are not blocked by tags then the confirm button will not be displayed.

## rotation
Rotation in degrees of the door (0 Degrees is vertical and the default).  Rotates around the square position.

## color
Doors can optionally be set to a color using #RRGGBB hexadecimal notation or by standard html color names.  Default is white.

## xposition
The horizontal position of the square to the left of the door.

## yposition
The vertical position of the square below the door.

## text
The text to be displayed when this door is selected.

```{rnd:hero}``` can be used to fill in a random hero name.  If used more than once in the same event the names will match.  This will change each time the door is selected.

```{rnd:<min>:<max>}``` can be used to insert a random number from min to max inclusive.  This is generated for every entry, every time the door is selected.

[[This|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used as well as the symbols listed [[here|SpecialSymbols]].

## button\<num\>
See [[Event|QuestIniEvent]].  A cancel button will be added to the end of the list.

## event\<num\>
See [[Event|QuestIniEvent]].

## quota
See [[Event|QuestIniEvent]].

## maxhero
See [[Event|QuestIniEvent]].

## minhero
See [[Event|QuestIniEvent]].

## hero
See [[Event|QuestIniEvent]].

## add
See [[Event|QuestIniEvent]].

## remove
See [[Event|QuestIniEvent]].

## trigger
See [[Event|QuestIniEvent]].

## flags
See [[Event|QuestIniEvent]]..

## set
See [[Event|QuestIniEvent]].

## clear
See [[Event|QuestIniEvent]].

## threat
See [[Event|QuestIniEvent]].

## randomevents
See [[Event|QuestIniEvent]].

## delayedevents
See [[Event|QuestIniEvent]].

## mincam
See [[Event|QuestIniEvent]].

## maxcam
See [[Event|QuestIniEvent]].

Back to [[QuestIniDetails]].