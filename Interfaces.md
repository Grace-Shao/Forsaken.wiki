_Note: implementation is not final_
# [IDamageable.cs](https://github.com/Grace-Shao/Forsaken/blob/main/Assets/Scripts/Interfaces/IDamageable.cs)
Any object that has health/can take damage implements this interface. 

**_Attributes_**
- Health (int): the maximum amount of health this game object should have on scene load
- Cooldown (float): how long is the game object invincible after taking damage 
  - set to zero for no cooldown/immediate death

**_Methods_**
- ApplyDamage(int) → void: currently must be implemented by the object class because damage behavior varies
  - typically decrements health by the parameter

# [Enemy.cs](https://github.com/Grace-Shao/Forsaken/blob/main/Assets/Scripts/Interfaces/Enemies/Enemy.cs)
This is an abstract class for basic enemies with only 2 states: Move() and Attack()

**_Attributes_**
- Health, Cooldown (from IDamageable)
- Speed (float): how fast does the enemy Move
- TargetDistance (float): how far does the enemy have to be before beginning to Attack

**_Methods_**
- Init() → void: initialize any reference variables you might need
  - by default, initializes: animator, rigidbody, sprite, and the player
  - Override if you need more reference variables
- Move() → void: moves the enemy closer to the player and transitions to Attack when close enough
  - Override if you need more complex behavior
- Attack() → void: the actual enemy attack
  - you MUST override
- FacePlayer() → void: flips the sprite's local scale to be in the direction of movement
  - do NOT override
- ApplyDamage(int) → void (from IDamageable): decrements health and destroys the object if dead

# [Weapon.cs](https://github.com/Grace-Shao/Forsaken/blob/main/Assets/Scripts/Interfaces/Weapon.cs)
Anything that _does_ damage inherits from this abstract class. Can be used for melee, ranged weapons, AOEs, etc.

**_Attributes_**
- AttackDamage (int): how much damage does this weapon deal
- wielder (transform): which game object holds this weapon
- victim (transform): which game object gets hurt by this weapon

**_Methods_**
- Init() → void: initialize any reference variables you might need
- Attack(IDamageable) → void: applies damage to a damageable object

# [StateMachine.cs](https://github.com/Grace-Shao/Forsaken/blob/main/Assets/Scripts/Interfaces/StateMachine/StateMachine.cs)
This is a base Hierarchical Finite State Machine that is utilized by the state machines of more complex characters (ONE, HUE). 

**_Attributes_**
- moveSpeed (float): how fast is the character
- CurrentState (State): what is the current behavior of the character
- AppliedMovementX, AppliedMovementY (float): how much in the x/y direction is the character moving
- reference variables: Animator, RigidBody, Player, Sprite

**_Methods_**
- Init() → void: initialize any reference variables you might need and enters the starting state
  - by default: player, rigidbody, animator, sprite
  - override if you need more
- EnterBeginningState() → void: initialize the starting state and enter it
  - must override
- UpdateState() → update the current state and update the velocity of the character
  - override for more complex behavior
- JumpToState(State) → state: override the normal transition behavior and immediately enter the given state
- FaceMovement() → void: flips the sprite's local scale to be in the direction of movement
  - do NOT override

# [State.cs](https://github.com/Grace-Shao/Forsaken/blob/main/Assets/Scripts/Interfaces/StateMachine/State.cs)
The base state class for different character behaviors. 

**_Attributes_**
- context (StateMachine): the StateMachine implementation used by this specific state
- isBaseState (bool): true if the state has substates, false otherwise
- currentSubState (State): children state, default is none
- currentSuperState (State): parent state, default is none

**_Methods_**
- EnterState() → void: initialize starting variable values for the state
- UpdateState() → void: update variable values and perform behaviors
- ExitState() → void: reset state-specific variables
- CheckSwitchStates() → void: transition logic
- InitializeSubStates() → void: if base state, determine which sub state to enter
- SwitchState(State) → void: exit the current state and enter the given state
- SetSuperState(State) → void: if substate, create a child-parent relationship
- SetUpState(state) → void: if superstate, create a parent-child relationship