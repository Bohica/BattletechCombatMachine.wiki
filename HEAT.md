## 1 Requirements:

**Determining a Units Heat Scale - setup pre-mission**
* Dropdown for number Heat Sinks
  * Can select from a dropdown list
  * Can type in the number
* Checkbox to set the type of heat sink
  * Unchecked equals Single (1)
  * Checked equals Double (2)
* Checkbox to denote if measurements are entered in hexes or inches

**Exclusions**
* Units types that do not track heat
  * ProtoMechs
  * Infantry
  * Combat and Support Vehicles
* ICE-Powered Industrial Mechs generate no heat from movement

**Heat Tracking during a mission**
* Heat is tracked using a **Heat Scale**
  * The scale can range from 0-30
  * Each unit will have a varying maximum on the **Heat Scale** not to exceed 30
  * Round checkboxes that can be checked or unchecked by the user and functions initiated by the user.
  * Textbox to denote the number of disabled heat sinks
    * Default to 0
    * Should not exceed the number of heatsinks setup for the unit
    * Changing this number will disable the number of heat sinks affected 
  * Textbox to denote the number of destroyed heat sinks
    * Default to 0
    * Should not exceed the number of heatsinks setup for the unit
    * Changing this number will disable the number of heat sinks affected 
* Heat that exceeds the **Heat Scale (30)** is tracked using the **Heat Overflow Box**
  * The overflow ranges from 0-50
  * Square checkboxes that can be checked or unchecked by the user and functions initiated by the user.

**Heat Build UP**
* Movement
  * Dropdown to select the type of movement
    * Walking
    * Running
    * Jumping
  * Textbox to denote the distance moved
  * Jumping
    * any jump adds a minimum of 3 heat
    * +1 Heat added per MP (Movement Point)
    * 3 + (MP-3) = +Heat added for jumping
  * Walking equals +1 heat
  * Running equals +2 heat
* Attempting to Stand Heat
  * Textbox for number of attempts to stand
    * default to 0
    * Number of attempts to stand * 1 = +Heat from attempts to stand
* Engine Hits Heat
  * Checkbox for 1 engine hit
  * Checkbox for 2 engine hits
  * Engine hit heat increase
    * heat is applied each turn
    * +5 heat for each checked box to a maximum of +10 heat
* Weapon Heat
  * Each weapon has a different heat value to add in if used that turn
  * Textbox to enter the total heat from all weapons fired by the unit in that turn.
* Outside Heat
  * Heat from outside sources cannot exceed +15 per turn.
  * Textbox for heat from Environmental conditions to add
  * Textbox for heat from weapon attacks against the unit
  * Calculating outside heat
    * Environmental Heat + Weapon Attacks Against Heat = Extra Heat from Outside Sources
    * IF Extra Heat from Outside Sources is <= 15  THEN use Extra Heat from Outside Sources ELSE use +15

**Heat Dissipation**
* Water Heat Reduction
  * Checkbox if the unit is in water, checked equals yes
  * Textbox to denote the measured depth of water
  * Textbox to denote how many heat sinks are submerged
    * Don't forget to make sure submerged heat sinks are not disabled or destroyed
  * In Water heat reduction
    * Submerged heat sink reduction is doubled
    * 6 is the maximum benefit from water heat reduction
    * Calculating extra heat reduction from water
      * ((Submerged operational heat sinks * heat sinks type) * 2) * -1 = -Extra heat reduction from water
      * IF Extra heat reduction from water is <= 6  THEN use -Extra heat reduction from water ELSE use -6
* Heat Sink Dissipation
  * Each turn a unit will decrease its heat but the number of enabled and working heat sinks
    * Setup Heat Sinks - Destroyed Heat Sinks - Disabled Heat Sinks = Available Heat Sinks
    * Available Heat Sinks * Double/Single Checkbox = Possible Dissipation from Heat Sinks
    * Possible Dissipation from Heat Sinks + Water Heat Reduction = Heat Dissipated

**Calculating Heat per turn**
* **Current Heat + Heat Build Up - Heat Dissipation = New Heat Level at phases end**
* Display the calculation with variables to determine the new heat level
* Display a log list so that the user can see how their heat has changed from turn to turn
  * The turn by turn calculations
  * Include the list of Heat Effects for the turn

**Effects of Heat Level**
* Display a list of current Heat Effects on the Unit.
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/41791660@N05/30956854256/in/dateposted-public/" title="Heat Scale"><img src="https://c1.staticflickr.com/6/5709/30956854256_561e9f1330.jpg" width="355" height="500" alt="Heat Scale"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>  



## 2 The Rules:

Players adjust their units’ heat scales for units that track heat, to reflect any heat built up or lost during the turn. Resolve any temporary or permanent damage caused by excessive internal heat at this time. Heat effects may also damage a warrior, resulting in a Consciousness roll (see p. 41).  

ProtoMechs, infantry, and Combat and Support Vehicles do not keep track of heat. See Heat, **p.158**, for specific rules regarding such units during this phase.  

#### 2.1 Heat Points on p.158  
Players track a  ́Mech’s internal heat by the number of heat points it builds up. The greater the number of heat points, the greater the ’Mech’s internal heat. The player keeps track of his ’Mech’s heat points using the column of boxes on the ’Mech record sheet labeled Heat Scale. The Heat Scale records heat levels from 0 to 30 heat points. The Heat Overflow box is used to track heat levels above 30. As the ’Mech’s internal heat reaches various levels on the Heat Scale (see section 1.2.2), the ’Mech suffers the adverse effects listed for those levels.  

#### 2.2 BUILDING UP HEAT  
Different activities build up heat at different rates. A good MechWarrior balances the tactical value of an action against the heat it will add to his ’Mech. The Heat Point Table indicates the number of heat points generated by various actions and damage. It also shows the number of heat points a ’Mech can dissipate through its heat sinks and by standing in a water hex.  

**2.2.1 Heat Sink Types:** Heat sinks may be standard or double, though not all unit types can mount double heat sinks. Standard heat sinks dissipate 1 point of heat per turn, and double heat sinks dissipate 2 points of heat per turn.  

**2.2.2 ICE-Powered IndustrialMechs:** ICE-powered IndustrialMechs generate no heat from walking or running, a side effect of their engine and structural designs.  

**2.2.3 Jumping:** Jumping generates more heat than walking or running. Jump jets generate 1 heat point per Jumping MP expended, with a minimum of 3 heat points. For example, when a ’Mech jumps 1, 2 or 3 hexes, it generates 3 heat points. If it jumps 4 hexes, it generates 4 heat points; if it jumps 6 hexes, it generates 6 heat points; and so on.  

**2.2.4 Water:** Heat sinks dissipate twice as much heat when underwater during the Heat Phase. When a ’Mech is standing in Depth 1 water, only heat sinks mounted in the legs are underwater. A ’Mech standing in Depth 2 or deeper water or prone in Depth 1 or deeper water is completely submerged, so all of its heat sinks are considered underwater. Regardless of how many heat sinks are underwater, however, the ’Mech can shed no more than an additional 6 points of heat per turn.  

**2.2.5 Shutting Off Heat Sinks:** A MechWarrior may actually wish to build up heat in some situations, particularly if his ’Mech is equipped with triple-strength myomer (see p. 143). Building up heat is most easily accomplished by shutting off as many heat sinks as desired during the End Phase of any turn. Shut-off heat sinks dissipate no heat in the following Heat Phase, and may only be switched back on during a subsequent End Phase.  

#### 2.2.6 Outside Heat Sources  
Outside factors can also build up a unit’s heat. Different heat-causing weapons (see Weapons and Equipment, p.113), as well as environmental conditions (hostile environments and fire, both of which are covered in Tactical Operations), add heat to whatever a unit builds up with its own activities.  

All such outside heat sources—meaning any heat that does not come from a unit’s own movement and weapons fire—are tracked somewhat differently before being added to a unit’s own heat. These heat sources are cumulative, to a maximum of 15 heat points.  

> For example, during a Weapon Attack Phase, ’Mech A is struck with an Inner Sphere Plasma Rifle (see Weapons and Equipment Table, p. 303), as well as an SRM-6 loaded with inferno submunitions (see Infernos, p. 141). After rolling the heat generation for the Plasma Rifle (8 heat points) and rolling on the Cluster Hits Table for the amount of infernos that struck the target (a 9, resulting in 5 missiles hitting the target),  ́Mech A’s controlling player tallies the heat generated: 8 for the Plasma Rifle + 10 for the infernos (2 heat points per missile x 5) = 18. However, such outside heat sources can only inflict a total of 15 heat points in a turn, and so 3 points are wasted. After the controlling player determines the heat for ’Mech A’s movement and weapons fire, he adds the two numbers together.  

***

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/41791660@N05/30874149862/in/dateposted-public/" title="Heat Point Table"><img src="https://c7.staticflickr.com/6/5517/30874149862_d2b4c4057f.jpg" width="321" height="431" alt="Heat Point Table"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>  

#### 2.3 RECORDING HEAT BUILD-UP  

During the Heat Phase of every turn, each player adds up the heat points built up by his ’Mech, as well as any heat from outside sources (see Outside Heat Sources above). He then subtracts the heat dissipated by heat sinks and any additional dissipation if his ’Mech occupies a water hex. The result may be positive or negative. Add this number to the current level of heat shown on the Heat Scale. If the result is negative, adjust the Heat Scale downward; if the result is positive, adjust it upward. The Heat Scale cannot drop below 0. We suggest that players mark the Heat Scale with a pencil, because the heat level will rise and fall many times during the game.
Extremely High Heat: Heat higher than 30 causes a  ́Mech’s power plant to shut down, but has no additional effect. Restarting the  ́Mech takes longer, however, because the heat level must drop below 30 before the ’Mech’s reactor can function. Mark any heat generated beyond 30 in the Heat Overflow box on the record sheet. If the record sheet has no Heat Overflow box, write the extra heat points at the top of the Heat Scale. When dissipating heat, the heat overflow must be dissipated before a player can reduce the Heat Scale below 30.  

***

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/41791660@N05/30956854256/in/dateposted-public/" title="Heat Scale"><img src="https://c1.staticflickr.com/6/5709/30956854256_561e9f1330.jpg" width="355" height="500" alt="Heat Scale"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>  

### 2.4 EFFECTS OF HEAT  

Excessive heat causes a ’Mech to function less efficiently. It moves more slowly, fires less accurately and may shut down or even explode. Some of these effects are permanent; others disappear when the ’Mech cools.
The ’Mech suffers the effects listed below after players have adjusted the heat level for the turn as described in Recording Heat Build-up.  

#### 2.4.1 MOVEMENT  
At 5, 10, 15, 20 and 25 heat points, subtract the number indicated from the ’Mech’s Walking MP. For example, at anywhere from 5 to 9 heat points, subtract 1 from the ’Mech’s Walking MP. Remember that Running MP is 1.5 times the current Walking MP; if the Walking MP is reduced, the player must also recalculate his ’Mech’s Running MP, rounding fractions up.

This effect is not cumulative with any previous heat-caused loss of movement points. When a ’Mech’s heat build-up reaches 5 on the Heat Scale, its Walking MP is only reduced by 1. When the build-up reaches 10 on the Heat Scale, reduce Walking MP by 2 total, not by 2 more movement points.  

When heat build-up drops below the point at which these effects occur, the ’Mech regains 1 Walking MP, though previous applicable losses remain in force. For example, if the heat falls below 10 on the Heat Scale but remains at or above 5, the  ́Mech continues to suffer 1 MP until the heat drops below 5.  

**2.4.2 Jumping:** Reductions in Walking MP from heat build-up do not affect a ’Mech’s Jumping MP.  

#### 2.4.3 WEAPON ATTACKS  
At 8, 13, 17 and 24 heat points, add the number indicated to the ’Mech’s base to-hit number for weapon attacks. For example, at 8 heat points, add 1 to all base to-hit numbers for as long as the heat remains at or above 8. As with movement, these effects are not cumulative, and disappear when heat build-up is reduced.  

#### 2.4.4 SHUTDOWN  
At 14, 18, 22, 26 and 30 heat points, a ’Mech attempts to shut down its power plant automatically as a safety procedure. Until the MechWarrior restarts the reactor, the ’Mech is shut down.  

When a ’Mech shuts down, it is considered immobile, and its equipment ceases to function except for heat sinks and life support. (See also Piloting/Driving Skill Table, p. 60.) It cannot make attacks or move, and cannot build up more heat by its own actions. Even engine critical hits will not generate extra heat while the ’Mech is shut down. Outside in uences, such as weapons hits that generate heat, can create heat build-up, however.  

A shutdown ’Mech’s heat sinks continue to dissipate excess heat. For every turn that the ’Mech is shut down, the heat sinks dissipate as normal, and the player may attempt to restart the power plant during each Heat Phase. To do this, the player rolls 2D6. If the result is equal to or greater than the highest current Avoid number, the player can restart the power plant. A ’Mech may move and fire in the turn following the turn in which the power plant is restarted. When the heat drops below 14 on the Heat Scale, the power plant restarts automatically, even if the pilot is out of action.  

A MechWarrior can override the power plant’s safety shutdown procedure, as indicated by the Avoid number listed with the effect, though shutdown cannot be avoided at 30 or more heat points. If his  ́Mech’s heat is at or above 14, the player rolls 2D6 once during the Heat Phase. If the roll result is equal to or greater than the highest Avoid number corresponding to the ’Mech’s heat level, the pilot avoids shutdown for that turn. If heat accumulation reaches two or more trigger levels in one turn, roll 2D6 only once, against the highest Avoid number.  

Aimed Shots: Other players can target a shutdown  ́Mech with aimed shots (see p. 110).  

> A Hatamoto-Chi begins a turn with a Heat Scale reading of 4. During the turn, it fires both its PPCs and walks (generating 21 heat points). The BattleMech only has sixteen standard heat sinks working. They dissipate 16 heat points, leaving 5 to build up. During the Heat Phase, these 5 points are added to the 4 already on the Heat Scale, bringing the total to 9. In the next turn, the ’Mech must reduce its Walking MP by 1 (giving it a Walking MP of 3 and a Running MP of 5) and add +1 to its to-hit number for weapon attacks.  

> If the BattleMech repeats these actions in the next turn, the player must add 5 more heat points to the Heat Scale, bringing the total to 14. Now the player must make a 2D6 roll of 4 or higher to avoid shutdown. Even if he manages this, he must reduce the Hatamoto-Chi’s Walking MP by 1 more, to 2, until its heat falls below 10 on the Heat Scale. At the same time, the ’Mech fires its weapons with a +2 to-hit modifier.  

#### 2.4.5 AMMUNITION. 
If the heat level reaches or exceeds an Ammo Explosion threshold of 19, 23, or 28 heat points, the ammunition a ’Mech carries may explode. The MechWarrior can avoid the explosion by pure luck, as indicated by the Avoid number. If the  ́Mech’s heat is at or above 19, the player rolls 2D6 once during the Heat Phase. If the roll result is equal to or greater than the highest Avoid number corresponding to his ’Mech’s heat level, the pilot avoids an ammunition explosion for that turn. If heat accumulation reaches two or more trigger levels in one turn, roll 2D6 only once, against the highest Avoid number.  

When an overheated ’Mech’s ammo explodes, the ammunition critical slot with the most destructive ammo per shot explodes first. Ammo per shot is defined as the Damage Value done by one turn’s worth of shots. For example, the ammo per shot of a machine gun slot has a Damage Value of 2, an AC/10’s Damage Value is 10, an LRM-15 has a Damage Value of 15, and an SRM-6 has a Damage Value of 12. When the ’Mech carries two ammo slots with equivalent per-shot Damage Values, the ’Mech’s controlling player chooses which ammo explodes. All of the appropriate ammo type in a single critical slot explodes. If more than one critical hit slot holds the appropriate ammo type, the one with the most shots remaining explodes. If two or more locations have an equal number of shots remaining, randomly determine which one explodes. Resolve the explosion following the rules in ’Mech Critical Hit Effects, p. 125.  

**2.4.5.1 Exploding Weapons and Single-Shot Weapons:** Exploding weapons and their ammunition (such as Gauss rifles), as well as all single-shot weapons, do not explode from overheating.  

**2.4.5.1 MechWarrior Damage:** Ammunition explosions automatically injure the MechWarrior, inflicting 2 points of damage and requiring a Consciousness roll (see p. 41).  

#### 2.5 ICE-POWERED ’MECHS  
In addition to possible ammunition explosions avoid rolls, ICE-powered ’Mechs must make Fuel Explosion checks when their heat levels exceed 19, 23 and 28 points. The target number to avoid these explosions is the same as that required to avoid ammunition explosions at those heat levels. Failure results in an engine explosion, destroying the ’Mech.  

#### 2.6 DAMAGE TO MECHWARRIORS  
If life-support systems take a critical hit, the MechWarrior suffers 1 point of damage for every turn that the ’Mech’s internal heat reaches 15 or more. For every turn that the heat rises to or remains higher than 25, the MechWarrior suffers 2 points of damage.  

### 2.7 AEROSPACE UNITS are TBD