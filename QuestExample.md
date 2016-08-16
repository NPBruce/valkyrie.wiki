	[Quest]
	name="The Quest of Foo"
	description="Do things"
	start=EventStart

	; Each used tile side has an entry
	[Tile1A]
	; Rotation defaults to 0, can be 90, 180, 270
	; rotation=0
	; location in x of the left most squares
	xposition=0
	; location in y of the top most squares
	yposition=5

	; Tokens have unique names
	[TokenChest]
	xpostion=0
	ypostion=0
	desctription="A Chest"
	; Type can be 'search', 'villager' or 'other'
	type=search
	; Test provides pass/fail options
	; test=no
	; Event is what happens when used/passed
	event=EventSerach
	; Fail event for a fail
	; failevent=
	; Is this useable?
	; useable=no

	; Events can be triggered by things..

	[EventStart]
	Description="Go!"
	; Test provides pass/fail options
	; test=no
	; Event is what happens when finished/passed (optional)
	; event=
	; Fail event for a fail
	; failevent=
	; Add/remove gold (optional)
	; gold=0
	; Remove tokens (optional, list)
	; remove=
	; Add things (optional, list, takes tokens and tiles)
	add=Tile1A TokenChest

	[EventSearch]
	Description="Find Stuff!"
	; Test provides pass/fail options
	; test=no
	; Event is what happens when finished/passed (optional)
	; event=
	; Fail event for a fail
	; failevent=
	; Add/remove gold (optional)
	; gold=0
	; Remove tokens (optional, list)
	remove=TokenChest
	; Add things (optional, list, takes tokens and tiles)
	; add=


	; Doors have unique names - Needs work for unlocks
	[DoorBob]
	Description="Open Me!"
	; type can be standard (default) or locked
	; type=standard
	; location of top point
	ylocation=2
	; location of left point
	xlocation=3
	; Can be not openable if locked, replace with unlocked door using event
	; openable=no
	; Test provides pass/fail options
	; test=no
	; Event is what happens when finished/passed (optional)
	event=OpenBob
	; Fail event for a fail
	; failevent=
