# Event\<name\>
Information on an event that will happen in a dialog box.  This can be triggered from other events or game states.

EventEnd is a special event name, any event starting with this text will cause the quest to end on completion.

## xposition
Optional, if provided will move the camera to the horizontal position in squares.

## yposition
Optional, if provided will move the camera to the vertical position in squares.

## text
The text to be displayed when this event is triggered.

```{rnd:hero}``` can be used to fill in a random hero name.  If used more than once in the same event the names will match.  If the event is called multiple times the name may change.

```{rnd:<min>:<max>}``` can be used to insert a random number from min to max inclusive.  This is generated for every entry, every time the event is called.

[[This|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used as well as the symbols listed [[here|SpecialSymbols]].

If text is empty the event will complete silently without raising a dialog box.

## button\<num\>
button text to display for the event.  button1 is the first button in the list.  If more than 2 buttons are specified horizontal button size increases.  Can use [[symbols|SpecialSymbols]].  If there are 2 buttons and they are "Pass" and "Fail" they will be shown in green and red.

## event\<num\>
A space separated list of events to call if the associated button is pressed.  The first event which is not disabled due to flags will be triggered, the rest will be ignored (see randomevents for alternate opertaion).

## quota
An optional number that must be reached for event1 to trigger.  If this is not 0 only button1 will be displaced along with controls to enter a number.  If the number is greater than or equal to the quota event1 will trigger.  If the number is less than quota the input number will be saved and event2 will trigger.  If a saved number exists when this event is called the input number will be added to the number saved prevously.

## maxhero
Maximum number of Heroes that can be selected during this event.  Set to 0 to disable selection (default).

## minhero
The minimum number of Heroes required to be selected during this event.

## hero
Optional event name in which Heroes were selected to highlight during this event.  If maxhero is also set this selection can be changed.

## highlight
Can be set to true to trigger a highlight on the target location, defaults to false.

## add
An optional space separated list of names of tokens, tiles and doors.  These will be added to the map at the start of the event.  Items already added will not be affected.

## remove
An optional space separated list of names of tokens, tiles and doors.  These will be removed from the map at the start of the event.  Items not added will not be affected.

## trigger
An optional trigger for this event.  See [[list of supported triggers|EventTriggers]].

## flags
An optional space separated list of quest flags which must have been set by other events for this event to trigger.  Any flag names can be used by the quest, names that start with '#' are set by [[Valkyrie|ValkyrieFlags]] internally.

## set
An optional space separated list of quest flags to set with this event.  Cannot set flags starting with '#'.  Flags are created by this function.  If already set nothing will happen.

## clear
An optional space separated list of quest flags to clear with this event.  Cannot clear flags starting with '#'.  If the flag does not exist nothing will happen.

## threat
Amount to change threat by.  If preceded with at '@' character will set the threat level to the specified number.

## delayedevents
A space separated list of events to occur at a later stage.  Each event is shown as "<delay>:<event>" where <delay> is the number of rounds to delay.  The event will trigger at the end of the round.  Delayed events are sceduled regardless of the outcome of this event.

## randomevents
If set to true will randomly pick a non disabled event to trigger from the appropriate list rather than triggering the first available.

## mincam
If set true the position of this event will be used to set a minimum (bottom/left) camera limit.

## maxcam
If set true the position of this event will be used to set a maximum (top/right) camera limit.

Back to [[QuestIniDetails]].

[[QuestIniEvent080]]