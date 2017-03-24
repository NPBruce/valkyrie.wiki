# Puzzle\<name\>
A puzzle event displays a puzzle to be solved.  The puzzle can be closed and puzzle state will be saved, calling the event again will reopen the puzzle.  Once completed additional events can be triggered.

## class
The type of puzzle.  Options are "slide", "image" and "code".

## image

## skill
The skill icon to display (see [[SpecialSymbols]]).

## puzzlelevel
Puzzle difficulty level (default 4):
* slide: Minimum moves required to solve puzzle
* image: Number of horizontal puzzle pieces
* code: Length of code

## puzzlealtlevel
Secondary puzzle difficulty level (default 3):
* image: Number of vertical puzzle pieces
* code: Number of symbols

## image
Image to use for image class puzzles.  If image is not in a loaded content pack will use as a relative path (can use PNG and jpeg).

## add
See [[Event|QuestIniEvent]].

## remove
See [[Event|QuestIniEvent]].

## trigger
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
