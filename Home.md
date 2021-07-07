# Chase The Cure

A Virus has spread around, you have build a settlement to keep your people secure. Keep people alive, keep PANIC in check, hold tight until a cure is found.

## Ecosystem description: 

A virus has forced you to put a lot of people under vigilance through creating a settlement. People strive to survive, they come to you asking for asylum. Under such circumstances, some people have started stealing food from their neighbours. The player must find a cure before it is too late.

## WIN / LOSE

If the cure progress bar reaches its max, you win! If all agents die or panic reaches its max you lose!

## PANIC: 
Each death increases the level of panic, once it reaches its maximum game ends (defeat). If the player keeps panic at bay during a specific amount of time, game ends (victory)

## Resources: 
* Food - Depending on how much food is available, people recover HP, keep the same HP, or lose HP.
* Money - Expand your available agents with it
 
## Game areas: 
* Improvised hospital
* Military outpost
* Roads

## Ai archetypes && Ai routines 

* Soldiers: Patrol the settlement, defend the outpost where the food warehouse is. 
   * Patrol: Soldiers patrol the roads, following a curve
   * Alert: Soldiers head to the food warehouse to protect it from assailants
   * Attack: Soldiers attack any assailant inside the attack radius, every given amount of time, they reduce enemy's HP

> Flow: Soldiers will check for the alarm, if it is OFF they will patrol, and stop at each patrol end point for some time. If the alarm is triggered they will check for enemies around, if none is detected they will head towards the food warehouse in the outpost. Once there, they will stop and wait for the attackers, killing them when they get on range.

<p align="center"><img src="https://github.com/AitorSimona/ChaseTheCure/blob/master/Wiki/BehaviourTrees/SoldierBT.jpg">
</p>

* Scavengers: Can be sent out to gather food.
   * Patrol: Scavengers leave the settlement to look for food, and store it in the food warehouse
   * Idle: Scavengers stay put
   * Alert: Scavengers head to the military outpost to hide from assailants

> Flow: Scavengers will await player orders, if scavenge is issued they will leave the base. Once they reach their destination they can be asked to come back. If the alarm is triggered while they are in the base they will head to the hide position in the outpost, else they will head to the food warehouse and await further orders. 

<p align="center"><img src="https://github.com/AitorSimona/ChaseTheCure/blob/master/Wiki/BehaviourTrees/ScavengerBT.jpg">
</p>

* Scientists: Research a cure to the virus.
   * Patrol: Scientists move around the hospital investigating a cure
   * Idle: Scientists stay put
   * Alert: Scientists head to the living room in the hospital to hide from assailants

> Flow: Scientists will research the cure inside the hospital, stopping at patrol end points. If the alarm is triggered, they will head to hide position inside the empty hospital room.

<p align="center"><img src="https://github.com/AitorSimona/ChaseTheCure/blob/master/Wiki/BehaviourTrees/ScientistBT.jpg"></p>

* Assailants: Attack the settlement to steal food 
   * Alert: Assailants head to the food warehouse to steal food

> Flow: Assailants head to the food warehouse to steal food. If not killed they will continue to steal it.

<p align="center"><img src="https://github.com/AitorSimona/ChaseTheCure/blob/master/Wiki/BehaviourTrees/Assailant-NewcomerBT.jpg"></p>

* Newcomers: Come to ask for asylum and offer help 
   * They just await player's orders, die from starvation after a given period of time.

> Flow: They await role assignment, can also be exiled with KICK button

## NOTES
Once Patrolling is completed, some agents will decide to change patrol area randomly. You can send scavengers off to search for food, and once they arrive at their destination, make them return. You can assign which role each agent has, if the maximum number of agents has not been reached. 

## FEATURES

**1. Progression System:** Obtain food and money sending scavengers on a scavenge mission, then use them either to expand the base or cure your sick agents.

**2. Accessibility:** The UI is simple and straightforward, anyone can get used to the game mechanics just playing around a bit.

**3. Verbosity:** Most Agents will have an icon on top indicating what they are doing (except scavengers when awaiting orders). As stated previously, the UI shows current resources, agent attributes, sickness, cure cost... Everything is on the front page!

**4. Challenge:** You will start in a calm environment so to get used to the mechanics/UI, then you will have to give your best to survive, if food goes down to 0, your agents will soon die from starvation, so even if you are in a good situation, things could go south fast. This will make you think quickly and spend resources wisely.

**5. Measurable:** Discover a cure to win, the cure progress bar has to reach its maximum. Total time played and lost agents will rank how well you did. If all agents die or panic reaches its maximum you lose!

**6. Visuals and Audio:** Plenty of animations and UI tp make the game visually appealing. Background audio and wind to simulate postapocaliptic conditions. Alert and on click sounds to inform you of a game reaction.

**7. Game Loop:** Escape Menu (press ESC), you can go back to the main menu or quit the game.

**8. Entropy:** Newcomers have random attributes, so you have to to decide if they are good enough to replace any agents currently staffed. You have to send scavengers on a mission and keep track of the accumulated resources, timing is crucial. Agents can get sick, are they worth enough to get saved? Or will you let them die and recruit a better agent? You can kick anyone at anytime.

**9. Duration:**  A beginner should be able to complete the game in 10 minutes, with enough challenge and having fun. A pro could take less, build your strategy!

## Switch
When the settlement is attacked every agent is put in high alert, soldiers will defend the warehouse established in the military outpost, scientists will escape from attackers (hide). Scavengers are not affected.

## Skills:
  * Intelligence: Boosts scientist's effectiveness
  * Agility: Boost's scavenger's effectiveness. 
  * Strength: Boost's soldier's effectiveness

People come to the settlement to ask for asylum, check their skills to see if they can be useful to you! You can staff them at any department (give them any role). Take profit of their skills, staff them where they can give their max!
