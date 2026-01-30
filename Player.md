# Player State Flow-chart
![State Machine Diagrams (1)](https://github.com/user-attachments/assets/9a542402-018e-42ff-a59c-457a623e07a4)

_[flow chart as of 1/8/2026](https://miro.com/app/board/uXjVGTXcrl8=/?share_link_id=271518477728), subject to change as attack design changes_

**_Details to Note_**
* currently the player cannot hit and attack/shoot at the same time
* player cannot move while in air, but maintains momentum from before jump
* player CAN perform the dash attack in-air
* player has no movement control while the dash attack is occurring

# Design Decision Log
- (1/28/2026): player moveset will be expanded to have a parry and variables melee attacks (light, heavy, combo)