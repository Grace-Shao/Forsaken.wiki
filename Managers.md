_Note: implementation not complete_
# [Game Manager](https://github.com/Grace-Shao/Forsaken/blob/main/Assets/Scripts/Managers/GameManager.cs)
This script controls the current game state. One is required for every scene. 

**_Attributes_**
- reference variables: player, boss, cutsceneManager, aggroArea
- UI: lossScreen, winScreen
- numStages (int): how many boss stages are in this scene
- currentStage (int): what boss stage are we in now?
- fightStarted (bool): are we actively fighting
- isTransitioning (bool): are we in-between boss stages?
- gameOver (bool): did the boss or the player die
- bossStateMachine (BossStateMachine), playerStateMachine (PlayerStateMachine)

**_Methods_**
- BeginBattle() → void: enter the first boss stage
- BeginNextStage() → void: transition into the next boss stage
- UnlockPlayerAbility(int) → void: enable the new Player move associated with the number
  - 1 is ranged, 2 is dash
- CheckWinStatus() → determine if either the player or the boss is dead
- SetTimeScale(float) → slow down or speed up time
- Restart() → reload the scene

# [Cutscene Manager](https://github.com/Grace-Shao/Forsaken/blob/main/Assets/Scripts/Managers/CutsceneManager.cs)
This loads and plays the correct Timeline component based off the given parameters. It also disables player and enemy movement.

**_Attributes_**
- reference variables: player, boss, manager (GameManager)
- cutscenes (GameObject[]): an array of UI objects that hold the relevant Timeline components
- playerStateMachine, bossStateMachine
- currentCutscene (int): what cutscene should be played/stopped now?

**_Methods_**
- PlayCutScene(int) → void: load the correct cutscene based off the given index
- OnCutsceneStart() → void: signal receiver, disables player and enemy movement 
  - for the boss, jumps to the starting state to begin the next stage
- OnCutsceneEnd() → void: signal receiver, re-enables movement and stops the timeline from looping
  - for the boss, transition to the next stage
