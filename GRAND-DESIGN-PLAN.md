**SUPER ABSTRACT**   

COOL RPG BIG WORLD TRADING FACTIONS WHATEVER     

WHAT DO I WANT:      











## 1)CHARACTER DEVELOPMENT SYSTEM
characters would be the base of a game     

### stats:
**phys/magic powers**: direct increase of a damage, base ability to use some stuff: weak char will be very slow and inaccurate with a giant hammer  
**hp**: abstracted way to show character's health  
**rage stress blood**: three main battle characteristics, influence accuracy and have possible synergy with skills    
**hp, rage, stress rage targets** values toward which they will converge (influenced by perks, traits)  
**AI**: if it's an npc, then it will have non-dummy AI object connected to it, that will decide what the character should do. This is how npcs behaviour on world map would be represented. Could be actually used for automation of some actions that player could want to automate  
**stash** - bulk items  
**stash** - money  
**equip** - equipped items  

**reputation**  
**skills theory**  
**skills practice**  
**perks**  


**quests** quests given by this character

**explored areas** - areas without fog of war

**flags** in_battle, is_player, is_dead, etc (should compress during networking stage)


### actions on a world map:  
sell/buy  
(un)equip  
search for an enemy  
use local area action  
learn skill from local teacher  
use learned skill action  
start quest  

### actions in battle:  
use skill  
flee  
attack  
move  

## 2)Factions  
factions are unions of agents  
they can have influence in areas  
characters have reputations with factions  
they have leaders that can give out quests with reputation reward  

example:   
faction of colonists - produce food, hunt in steppes  
faction of mages - enchant weapons, buy food, sell magic stuff  
faction of steppe rats - attack colony, harm infrastructure  






## 3) Map  
### 3.1) Cells  
Cells are the smallest part of a map; they represent position of stuff on a map.  
Cells have following properties:  
have markets?  
access to water: probability to get water  
prey availability: probability to get meat  
local development: how developed the area is  
```
RURAL(0, 1, 2, 3) ALLOWS WORK FOR FOOD, ALLOWS THIEF
URBAN(0, 1, 2, 3) ALLOWS TO REST, ALLOWS MARKET, ALLOWS HOUSING, ALLOWS ENTERPRISES, ALLOWS THIEF
WILD (0, 1, 2, 3) ALLOWS HUNT
RUINS(0, 1, 2, 3) ALLOWS MARAUDERING

sum of all three is 3

conversion:
WILD  -> RURAL,
RURAL -> WILD , URBAN
URBAN -> RUINS,
RUINS -> WILD , RURAL

```




### 3.2) Areas  
Areas are collections of cells.  
Area store local influence of factions.  
Influence of factions decide which enemies and how much you could meet here.  
Influence of various factions performs various continuous changes to cells.  





## 4)trade  
trade is performed on  
goods market: bulk (food, magic reagents) trade  
items market: unique items (weapon, armour) auction-like trade  
character to character exchange: everything  




## 5)Battle
