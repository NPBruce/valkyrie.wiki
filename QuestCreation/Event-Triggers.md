The following triggers can be used in an [[QuestEditorGuideEvent]] or [[QuestEditorGuideSpawn]].

The event or spawn will be triggered when the condition for the event is reached.

<dl>
  <dt>EventStart</dt>
  <dd>Called at the start of the quest</dd>
  
  <dt>EndRound</dt>
  <dd>Called at the end of each round</dd>

  <dt>StartRound</dt>
  <dd>Called the the start of each round</dd>

  <dt>Defeated&lt;monster&gt;</dt>
  <dd>Called when that type of monster is defeated</dd>

  <dt>DefeatedUnique&lt;monster&gt;</dt>
  <dd>Called when that type of monster is defeated or the unique in that group</dd>

  <dt>Defeated&lt;spawn&gt;</dt>
  <dd>Called when that type of monster spawned from the specified event is defeated</dd>

  <dt>DefeatedUnique&lt;spawn&gt;</dt>
  <dd>Called when that type of monster spawned from the specified event is defeated or the unique in that group</dd>

  <dt>NoMorale</dt>
  <dd>The party has run out of morale (less than 0)</dd>

  <dt>Eliminated</dt>
  <dd>Called at the end of the round after an investigator is marked as eliminated</dd>

  <dt>Mythos</dt>
  <dd>Called during the mythos phase</dd>

  <dt>EndInvestigatorTurn</dt>
  <dd>Called during after investigators have finished and before mythos phase</dd>

  <dt>BeforeMonsterActivation</dt>
  <dd>Called after Mythos and before monsters activate</dd>
<dl>