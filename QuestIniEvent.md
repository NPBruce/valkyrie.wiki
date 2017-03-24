# Event<Name>
Information on an event that will happen in a dialog box.  This can be triggered from other events or game states.

EventEnd is a special event name, any event starting with this text will cause the quest to end on completion.

## xposition
Optional, if provided will move the camera to the horizontal position in squares.

## yposition
Optional, if provided will move the camera to the vertical position in squares.

## text
The text to be displayed when this event is triggered.

"{rnd:hero}" can be used to fill in a random hero name.  If used more than once in the same event the names will match.  If the event is called multiple times the name may change.

"{rnd:<min>:<max>}" can be used to insert a random number from min to max inclusive.  This is generated for every entry, every time the event is called.

[[This|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used as well as the symbols listed [[here|SpecialSymbols]].

If text is empty the event will complete silently without raising a dialog box.

## event

A space separated list of events to call if the dialogue is confirmed or passed (optional).  The first event which is not disabled due to flags will be triggered, the rest will be ignored.

## failevent

Optional setting for pass/fail dialogue. If set the confirm button is replaced with a pass button and a fail button is added.  This is set to a space separated list of events which will trigger on failure.  The first event which is not disabled due to flags will be triggered, the rest will be ignored.

### maxhero

Maximum number of Heroes that can be selected during this event.  Set to 0 to disable selection (default).

## minhero
The minimum number of Heroes required to be selected during this event.

## hero
Optional event name in which Heroes were selected to highlight during this event.  If maxhero is also set this selection can be changed.

## highlight
Can be set to true to trigger a highlight on the target location, defaults to false.

## add
An optional space separated list of names of tokens, tiles and doors.  These will be added to the map at the start of the event.

## remove
An optional space separated list of names of tokens, tiles and doors.  These will be removed from the map at the start of the event.

## trigger
An optional trigger for this event.  See [[list of supported triggers|EventTriggers]].

EndRound - Called at the end of each round
EndRound1 - Called at the end of round 1 (replace 1 with desired round)
Defeated<MonsterName> - Called when that type of monster is defeated
DefeatedUnique<MonsterName> - Called when that type of monster is defeated or the unique in that group
NoMorale - The party has run out of morale (less than 0)

## confirmtext
Text to use on confirm button, defaults to "Confirm" or "Pass", if used sets color to white.

## failtext

Text to use on fail button, defaults to "Fail", if used sets color to white.

## flags
An optional space separated list of quest flags which must have been set by other events for this event to trigger.  Any flag names can be used by the quest, names that start with '#' are set by [[Valkyrie|ValkyrieFlags]] internally.

"#monsters" is a special flag that is set when monsters are present and cleared when they are not.

"#2hero" "#3hero" etc are set based on the number of heros.

"#TT" "#MoR" etc are set based on expansions.

### set

An optional space separated list of quest flags to set with this event.

### clear

An optional space separated list of quest flags to clear with this event.

### threat

Amount to change threat by.  If preceded with at '@' character will set the threat level to the specified number.

### randomevents

If set to true will randomly pick a non disabled event to trigger from the appropriate list rather than triggering the first available.
