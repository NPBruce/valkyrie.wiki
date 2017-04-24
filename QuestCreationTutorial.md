# Quest Creation Tutorial
Create Two Rooms, a Door and a Monster Group

## Create a New Scenario
* On the main menu select 'Quest Editor'
* Select 'New'
* Select the 'Quest \<num\>' entry which is added

## Add a Tile
* Select 'Quest' at the top left to access to component selection screen
* Select 'Tile' to select a Tile
* Select '{New Tile}' To create a new Tile

## Configure Entry Tile
* Select 'E' after "Tile0" and name the tile "Entry" (will show as "TileEntry")
* Select tile button to pick desired tile from list
* Select Rotation to rotate tile

## Add a Second tile
* Select 'Entry' at the top left to access tile selection screen
* Select '{New Tile}' To create a new Tile

## Configure Second Tile
* Select 'E' after "Tile0" and name the tile "Second" (will show as "TileSecond")
* Select tile button to pick desired tile from list
* Select Rotation to rotate tile
* Select '><' button then select a place on the board to locate

## Add a Door
* Select 'Tile' at the top left to access to component selection screen
* Select 'Door' to select a Door
* Select '{New Door} to create a new Door

## Configure Door
* Select 'E' after "Door0" and name the door "Entry" (will show as "DoorEntry")
* Select Rotation to rotate door
* Select '><' button then select a place to positions the door between the two tiles
* Select 'Colour' and pick a colour for the door
* Select 'Event' to go to the event configuration screen
    * Under 'Dialog:' enter "This is a door."

## Create the First Event
* Select 'Door' at the top left to access to component selection screen
* Select 'Event' to select an Event
* Select '{New Event}' To create a new Event

## Configure the First Event
* Select 'E' to rename to "Start"
* Select 'Unused' to set to 'Camera'
* Select '`' and position event in the middle of the entry tile
* In 'Dialog' Enter "Place the entry tile and door."
* Select 'Trigger' and select 'EventStart'
* Select '+' after 'Add Components:' and select TileEntry
* Select '+' after 'Add Components:' and select DoorEntry

## Create Heroes Event
* Select 'Start' at the top of the screen to select an Event
* Select '{New Event}' To create a new Event

## Configure Heroes Event
* Select 'E' to rename to "Heroes"
* Select 'Unused' until 'Highlight' is displayed
* Select '><' and position event on the starting space
* In 'Dialog' Enter "Place Heroes adjacent to the indicated space."

## Create Place Tile Event
* Select 'Heroes' at the top of the screen to select an Event
* Select '{New Event}' To create a new Event

## Configure Place Tile Event
* Select 'E' to rename to "PlaceTile"
* Select 'Unused' until 'Camera' is displayed
* Select '~' and position event on the centre of the second tile
* In 'Dialog' Enter "Place the second tile."
* Select '+' after 'Add Components:' and select TileSecond
* Select '+' after 'Remove Components:' and select DoorEntry

## Create Spawn
* Select 'Event' at the top left to access to component selection screen
* Select 'Spawn' to select a Monster Spawn
* Select '{NEW:Spawn}' To create a new Monster Spawn

## Configure Spawn
* Select 'E' to rename to "Cave"
* Select '><' and position on a space of the second tile
* Select '+' after 'Req.' and select 'Cave'
* Select '-' before anything listed under 'Types:'
* Select 'Event'
    * In 'Dialog' Enter "Place {type} on the indicated space."

## Tigger SpawnCave from EventPlaceTile
* Select "EventPlaceTile"
* Select 'Next Events'
    * Press '+' on the left under 'Continue' and select "SpawnCave"

## Trigger EventPlaceTile from DoorEntry
* Select "DoorEntry"
* Select 'Event'
    * Select 'Next Events'
        * Select 'Continue' and enter "{action} Open"
        * Press '+' on the left under '{action} Open' and select "EventPlaceTile"

## Trigger EventHeroes from EventStart
* Select "EventStart"
* Select 'Next Events'
    * Press '+' on the left under 'Continue' and select "EventHeroes"