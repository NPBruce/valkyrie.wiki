# QItem\<name\>
An item that will be used in the quest.  Items are picked at the start of the quest and can be repicked by setting $restock to 1.

## itemname
A space separated list of component items.  If no traits are provided then the first item on this list which is available will be selected.  Otherwise this is a list of items that will NOT be selected.

## traits
A list of traits that the provided item must match.

## traitpool
A list of traits that the provided item must match at least one of.

## starting
If true this will be provided to investigators at the start for MoM.

Back to [[QuestIniDetails]].