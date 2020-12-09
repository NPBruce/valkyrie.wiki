# CustomMonster\<name\>

## Functional
### base
This is the monster type to use for all information not provided in the quest.

### image
Relative path to image to use for the monster.

### imageplace
Relative path to image to use for the monster placement (medium and massive monsters).

### activation
D2E:
A space separated list of [[monster activations|QuestIniActivation]], can include standard and custom activations.

MoM:
If provided is a name of an event to trigger when a monster activates.  This will happen instead of any standard activations.

### health
Amount of health the monster has.

### healthperhero
Multiply this by the number of heroes and add the health value.  These values are floats and the final value is rounded to the nearest int.

### horrorevent (Format 5+, MoM only)
If provided is a name of an event to trigger when a horror check is performed.  This will happen instead of any standard checks.

### evadeevent (Format 5+, MoM only)
If provided is a name of an event to trigger when an evade check is performed.  This will happen instead of any standard checks.

### horror (Format 7+, MoM only)
The horror rating shown on during horror checks.

### awareness (Format 7+, MoM only)
The awareness shown during evade checks.

### attacks (Format 9+, MoM only)
A space separated list of custom attack types and the number of custom attacks, with type and number ':' separated.  If a type is not provided default investigator attacks will be used.

## Text
### \<sectionname\>.monstername
Display name for the monster.

### \<sectionname\>.info
Text to display for monster info.

[[This|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used as well as the symbols listed [[here|SpecialSymbols]].

```{var:<Var>}``` can be used to fill in a Var value.

### \<sectionname\>.Attack_\<type\>_\<num\>
Text to display for investigator attack.

[[This|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used.

Back to [[QuestIniDetails]].