# State Machine Flow

![My First Board](https://github.com/user-attachments/assets/e7839998-5010-4682-a048-4dfbc357e737)

_[Boss State Machine Diagram (1/8/2026)](https://miro.com/app/board/uXjVGTXcrl8=/?share_link_id=428258922046), subject to change attack designs alter_

_**General Flow**_
1. Begin Battle
2. Enter Stage currentStage 
   * currentStage starts at 1 and goes to numStages, typically 3
3. Based off the position of the player, enter the the relevant attack substate
   * Is the player outside of the attack range and the grapple range? BossWalkState
   * Is the player outside the attack range but in the grapple range? BossGrappleState (phases 2 and 3 only)
   * Is the player within attack range? BossAttackState
   * Did the boss finish their attack? BossIdleState
4. Once the Boss' health is 0, increment currentStage, reset the health, and enter the next stage

**_Why Substates?_**
* eventually we'll have each stage having different abilities
* We use the stages as base states to keep better track of what abilities HUE can and cannot use
* the abilities are the substates of the stages