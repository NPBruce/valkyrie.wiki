# Proposed Campaign System

## Vars

Vars will be available in 4 types:
* Start with a letter - quest and campaign vars that valkyrie does not use and are cleared at the end and start of a quest
* Start with '#' - Valkyrie vars that can be read by the quest or campaign
* Start with a '$' - Valkyrie vars that can be read and written to by the quest or campaign (valkyrie defined function)
* Start with a '%' - Quest and campaign vars that are NOT cleared at the end or start of a quest

### Specific vars
* $sellratio - how much gold is gained from selling items
* $gold - Party gold
* $fame - Party fame
* $nofame - If set $fame will be used as act number
* $xp - Base XP for all party members (some may have bonus XP)

## Structure

Campaigns will be stored in ini format much like the quest data format.  User facing strings will be in a localisation text file (in progress for quests currently).  Additional images (png/jpeg) and audio (ogg vorbis) can be used.  Valkyrie packages can include campaign files and multiple quests

## Events

Campaigns will have events that work much like quest events.  They will have:

### Quest
Starts a quest (relative path provided)

### Image
Image to use as a screen background.

### User text
Text to display.

### Button/next event list/randomevents
As per quests.  Can select 'TravelEvent' as a special included event.

### trigger
Can trigger from travel event finished

### Quota
As per quests

### Hero selection/display
Change for both campaign and quest events: If selection display is used and $xp is changed, change will instead affect only the selected heroes ($xp itself will not change).

### remove/add
As per quests

### audio
As per quests

### conditions/operations
As per quests

## Tokens
Tokens can be used to place clickable images on the screen.  Like quests they contain event data and the event can be cancelled.  Unlike quests they use scenario images not provided content.

## Shop
An event that will display a shop interface like RtL cities, items can be purchased and sold.

It contains a list of Items and a reroll option (if set will repick items, if not provide same options).

## Item

An item that is available at a store.  Has a trait pool and trait requirements to restrict options.

# Examples
## Intro with scene artwork
Create an event with the artwork set to the background and provide the flavour text.  Background can be changed to a map or other image on a later event (or go directly to quest).

## Quest selection map
Create tokens for all quests, then add them with an event that sets the map as a background image.  These tokens prompt for starting the quest.

## Travel Events As per RtL
Event sets TravelEvent as it's next event, Valkyrie provides a random travel event.  Use travel finished trigger to continue event stream.

## Travel Events As per D2E base
Create a Token that highlights the travel icon on the map.

Event adds highlight token, sets '$' type travel trait and TravelEvent as it's next event, Valkyrie provides a random matching travel event.  Use travel finished trigger to continue event stream and remove token.

Alternative: Change the map to another image

## City D2E style
Change the background image to a city and raise a shop with a number of items with no traits with $nofame set to 1 and #fame set to the act.  Reroll each time.

## City RtL style
Change the background image to a city and have an event with a number of city options.  One of them raises a shop with a number of items of different traits (weapon, armour, etc).  Reroll shop after leaving city.
