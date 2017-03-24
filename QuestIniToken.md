# Token<Name>
Information on a token that exists on the map.  Villages, objectives and search tokens are all tokens.  Note that all tokens are hidden until revealed with an event.  Tokens work as events which is triggered when the token is selected.  Token events however have an additional button to cancel the event.

## type
Type of token to display, default is 'TokenSearch'.  Options are from the included in the content packs.

## xposition
The position of the horizontal position of the token in squares.

## yposition
The position of the vertical position of the token in squares.

## text
The text to be displayed when this token is selected.

"{rnd:hero}" can be used to fill in a random hero name.  If used more than once in the same event the names will match.  This will change each time the token is selected.

"{rnd:<min>:<max>}" can be used to insert a random number from min to max inclusive.  This is generated for every entry, every time the token is selected.

[[This|https://docs.unity3d.com/Manual/StyledText.html]] markup can be used as well as the symbols listed [[here|SpecialSymbols]].

If text is empty the event will complete silently without raising a dialog box.

## event
A space separated list of events to call if the dialogue is confirmed or passed (optional).  The first event which is not disabled due to flags will be triggered, the rest will be ignored.

## failevent
Optional setting for pass/fail dialogue. If set the confirm button is replaced with a pass button and a fail button is added.  This is set to a space separated list of events which will trigger on failure.  The first event which is not disabled due to flags will be triggered, the rest will be ignored.

### maxhero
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

## confirmtext
See [[Event|QuestIniEvent]].

## failtext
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

