
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [What are flags?](#what-are-flags)
- [Written by Valkyrie](#written-by-valkyrie)
- [Used by Mythos events](#used-by-mythos-events)

<!-- /code_chunk_output -->


# What are flags?
Flags are special build in variables that can not be updated be scenario owners. The can be used for variable tests.

# Written by Valkyrie
* #monsters: Monsters are present
* #heroes: Number of Heros/Investigators selected for the quest
* #Hero{HeroName}: Set to one if a specific hero/investigator has been selected for the quest (e.g. HeroWidowTarha)
* #eliminated: An investigator has been marked as eliminated
* #fire: Fire has been marked as set
* #<content>: Set for all content packs by id (e.g. #LoR for Descent expansion **Labyrinth of Ruin**)

Some have other specifics:
* #fire - Events that happen to investigators in a fire (controlled by Valkyrie)
* mythosDarkness - Events that happen to investigators in darkness
* mythosDiscardItem - Events that may cause investigators to discard an item
* mythosKey - Events that affect investigators with a key

# Used by Mythos events
Level (all have one of these):
* mythosHelp - Events that help investigators (may have side effects)
* mythosFlavor - Events that do not have any game effect
* mythosMinor - Events that do not have a large impact
* mythosMajor - Events that have a large impact
* mythosDeadly - Events that will mess you up

Some may also have:
* mythosIndoors - Events that affect investigators indoors
* mythosOutdoors - Events that affect investigators outdoors

Some happen in locations:
* mythosStreetCorner
* mythosAlleyCorner
* mythosAlley
* mythosStreet
* mythosHall
* mythosLibrary
* mythosKitchen
* mythosBallroom
* mythosCrypt
* mythosGraveyard
* mythosMorgue
* mythosBeach
* mythosDock
* mythosPier
* mythosBathroom
* mythosOffice
* mythosStudy
* mythosTownSquare
* mythosLounge
* mythosStairs
* mythosRiver
* mythosDiningRoom
* mythosBedroom
* mythosStorageRoom
* mythosHallStairs
* mythosAtticStorage

Some have other specifics:
* #fire - Events that happen to investigators in a fire (controlled by Valkyrie)
* mythosDarkness - Events that happen to investigators in darkness
* mythosDiscardItem - Events that may cause investigators to discard an item
* mythosKey - Events that affect investigators with a key
