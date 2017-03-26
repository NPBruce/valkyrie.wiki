[[QuestEditorGuide]]

# Event Selection

![](https://raw.githubusercontent.com/NPBruce/valkyrie/master/wiki/Event.png)

## Event

This is the component selector, pressing this will allow you to select, create and delete components.  See also [[QuestIniEvent]].

NEEDS UPDATE

## Name (Start)

This is the component name, pressing this will allow you to select and create MPlaces.  Any events that start with 'End' will cause the quest to end.

## E

This button is for renaming the component.

## Position

Select this then select somewhere on the board to set a position, >< for snap ~ for free location.

## Position Type (Unused)

Change between Unused, Camera (jump to location), Highlight, minCam and maxCam.  This is not available for doors, tokens, monsters and puzzles.

minCam will use the position to limit how far left/down the camera can go.
maxCam will use the position to limit how far right/up the camera can go.

## Flags

Go the the [[Flags|QuestEditorGuideEventFlags]] configuration screen.

## Next Events

Go the the [[Next Events|QuestEditorGuideEventNextEvents]] configuration screen.

## Dialog

Content of the event to be displayed

## Trigger

An optional trigger for this event.  See [[list of supported triggers|EventTriggers]].

## Selection

Optional event that had hero selection, these heroes will be highlighted.

# Min

Minimum number of heroes that must be selected to complete the event.  Unused if Max is 0.

# Max

Maximum number of heroes that must be selected to complete the event.  This turns on hero selection if not 0.  If a Selection event is also present this will setup the selection, which can then be changed.

# Threat
Amount to change the threat by.  If '@' is selected threat will be set to the number.

# Add Components

List of Doors, Tokens and Tiles to add to the board.  Items already on the board will have no effect.

# Remove Components

List of Doors, Tokens and Tiles to remove from the board.  Items not on the board will have no effect.

## Back

Return to last selected component.

# Event Selection

![](https://raw.githubusercontent.com/NPBruce/valkyrie/master/wiki/Event2.png)

## Event

This is the component selector, pressing this will allow you to select, create and delete components.

## Name (Start)

This is the component name, pressing this will allow you to select and create MPlaces.  Any events that start with 'End' will cause the quest to end.

## E

This button is for renaming the component.

## Trigger Events

A list of events to trigger.  The first event on the list that is not blocked by flags will trigger, the rest will not.

## Fail Events

A list of events to trigger on a failure.  The first event on the list that is not blocked by flags will trigger, the rest will not.  If there are any events in this list a 'Fail'/'Pass' dialog is used.

# Flags

A list of flags that must be set for this event to trigger.

# Set

A list of flags to set when this event triggers.

# Clear

A list of flags to clear when this event triggers.

## Back

Return to main event screen.