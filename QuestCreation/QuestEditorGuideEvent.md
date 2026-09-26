[[QuestEditorGuide]]

# Event Selection

![](./Images/QuestEditorGuideEvent1.png)

## Event

This is the component selector, pressing this will allow you to select, create and delete components.  See also [[QuestIniEvent]].

![](./Images/QuestEditorGuideEvent2.png)

## Name (Start)

This is the component name, pressing this will allow you to select and create MPlaces.  Any events that start with 'End' will cause the quest to end.

## Position

Select this then select somewhere on the board to set a position, >< for snap ~ for free location.

## Position Type (Unused)

Change between Unused, Camera (jump to location), Highlight, minCam and maxCam.  This is not available for doors, tokens, monsters and puzzles.

minCam will use the position to limit how far left/down the camera can go.
maxCam will use the position to limit how far right/up the camera can go.

## Vars

Go the the [[Vars|QuestEditorGuideEventVars]] configuration screen.

## Next Events

### Ordered

Change between ordered and random next event selection.

### Quota

An optional number that must be reached for event1 to trigger. If this is not 0 only the first button will be displayed along with controls to enter a number. If the number is greater than or equal to the quota the first button event will trigger. If the number is less than quota the input number will be saved and the second button event will trigger. If a saved number exists when this event is called the input number will be added to the number saved previously.

### Add buttons

Add a new confirmation button which will have its own list of events

### Button Name

Buttons can be renamed and '-' can be used to remove a button.  [[Symbols|SpecialSymbols]] can be used.

### Events

Each button has a list of events.  The first event which is not disabled due to flags will be triggered, the rest will be ignored (unless random is used).

## Dialog

Content of the event to be displayed. See [[list of default texts and symbols|SpecialSymbols]]. You can reference  dialog text of another event by writing `{qst:<event name>.text}`. This function comes in handy if you have more than one event with the same dialog text.

## Trigger

An optional trigger for this event.  See [[list of supported triggers|EventTriggers]].

## Audio
An audio content or quest ogg file to play when this event occurs.

## Selection

Optional event that had hero selection, these heroes will be highlighted.

### Min

Minimum number of heroes that must be selected to complete the event.  Unused if Max is 0.

### Max

Maximum number of heroes that must be selected to complete the event.  This turns on hero selection if not 0.  If a Selection event is also present this will setup the selection, which can then be changed.

### Using the Selected Hero's Name in Dialog
If your scenario requires a specific investigator to perform a task (e.g., reading a tome, opening a cursed door, or volunteering for a test), you can force the players to choose a hero and then dynamically display that chosen hero's name in your text.

**Step 1: Create the Selection Event**
1. Create a new Event and name it `EventSelectHero`.
2. In the event's **Dialog** box, write your prompt: *"Who will step forward?"*
3. Set **Min** to `1` and **Max** to `1`. (This tells Valkyrie to pop up the native hero selection UI with the portraits of all active heroes).
4. Set the next event button to point to your follow-up event (e.g., `EventDisplayHeroName`).

**Step 2: Create the Display Event**
1. Create a second Event and name it `EventDisplayHeroName`.
2. In the dialog text for this event, you can now use the special component reference tag `{c:<YourEventName>}` to print the hero's name. 
3. For example, write: `"{c:EventSelectHero} steps forward to read the tome!"`

When `EventSelectHero` triggers, the game forces the players to click a hero/investigator portrait on the left.
<img alt="grafik" src="https://github.com/user-attachments/assets/e5559fc7-a8bc-4abf-89aa-311470ff41fa" />


The game transitions to `EventDisplayHeroName`, checks which hero/investigator was clicked, and seamlessly injects their name into the `{c:EventSelectHero}` text block! *(Note: The `{c:EventName}` reference will always fetch the name of the **first** hero selected by that event).*

`events.txt` example:
```
[EventSelectHero]
buttons=1
event1=EventDisplayHeroName
minhero=1
maxhero=2

[EventDisplayHeroName]
buttons=1
event1=EventHeroSelectionDone

```

`localization.english.txt` example:
```
EventSelectHero.text,"<i>Who will step forward</i>? \n\nPlease click at a hero icon on the left to choose a hero"
EventSelectHero.button1,Confirm Selection
EventDisplayHeroName.text,The hero {c:EventSelectHero} was selected!
EventDisplayHeroName.button1,Continue
```

<img alt="grafik" src="https://github.com/user-attachments/assets/13228fd4-a299-4f2c-8b6c-c46a140d709e" />


### Branching Based on Present Heroes/Investigators
If you want to trigger specific dialogs or personal quests based on whether a specific hero/investigator is playing—without requiring the player to select them—you cannot dynamically print their name using `{c:EventName}` because they haven't been manually selected in an event.

Instead, you must use the `#Hero<HeroName>` variables as a requirement (Req) to trigger a specific branching event where you hardcode the hero's name into the text.

**How to set it up:**
1. Create an event (e.g., `EventPersonalQuestTarha`) and set its requirement (Req) to test for the specific hero/investigator: `#HeroHeroWidowTarha == 1`.
2. Because you know this event will *only* trigger if Widow Tarha is in the game, you can safely hardcode her name directly into the dialog box: *"Widow Tarha finds a strange artifact..."*
3. *Note: If you want to do this for multiple heroes, you must create a separate branch/event for every possible hero, each checking their specific `#Hero` variable and containing a hardcoded text box for them.*

## Add Components

List of Doors, Tokens and Tiles to add to the board.  Items already on the board will have no effect.

## Remove Components

List of Doors, Tokens and Tiles to remove from the board.  Items not on the board will have no effect.

## Back

Return to last selected component.