[[QuestEditorGuideEvent]]

# Event Next Events Selection

![](https://raw.githubusercontent.com/NPBruce/valkyrie/master/wiki/EventNextEvents.png)

## Ordered

Change between ordered and random next event selection.

## Quota

An optional number that must be reached for event1 to trigger. If this is not 0 only the first button will be displayed along with controls to enter a number. If the number is greater than or equal to the quota the first button event will trigger. If the number is less than quota the input number will be saved and the second button event will trigger. If a saved number exists when this event is called the input number will be added to the number saved previously.

## Add buttons

Add a new confirmation button which will have its own list of events

## Button Name

Buttons can be renamed and '-' can be used to remove a button.  [[Symbols|SpecialSymbols]] can be used.

## Events

Each button has a list of events.  The first event which is not disabled due to flags will be triggered, the rest will be ignored (unless random is used).

## Back

Return to main event screen.