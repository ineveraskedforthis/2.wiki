**SUPER ABSTRACT**   

(almost nothing is implemented)

tldr RPG BIG WORLD TRADING FACTIONS COOP WHATEVER     

Open world, role playing game with agent based simulation, taking action on a small colonial island with weird creatures.  
Player could try to achieve various goals like becoming min-maxed rat-slaying killing machine, wealthy colonial trader, craftsmen guild master, famous hunter or just look how the island is burning because of his successful attempt to exploit and break simulation loop.
Main (planned) features written in a very abstract way:  

1. Simulation agents: non player agents are engaging in various activities along the player: guards keep order in a colony, merchants buy low in one place and sell high, adventurers are immigrating to colony, seek glory and die and etc. Player will act on equal parts with them.    

2. Turn-based battles against both weak and completely unfair enemies. Use your hard learned skills to fight your way through or try to flee away.  

3. Various trade options: trading in bulk on markets, betting on magical items on an auction. Setting up enterprises that produce and sell stuff for you while you are away is also planned. An ability to work on these enterprises.  

4. A lot of perks and character traits that could form synergies with each other and make some of your weaknesses into a strength, or overall increase your powers if you want to take a safe route.  

5. Explore a huge map filled with hand crafted unique creatures like graci or elodinos. And they will be not amused by your attempts to feed your power with their souls  

6. Get reputation within various factions controlling the colony and the island and unlock access to their markets, territories and teachers while helping them to colonize or just defend their areas.  

9. Multiplayer: set up a server locally or online and play with others. Not guaranteed to work with big amount of players.  

WHAT DO I WANT:      

FEEDBACK LOOPS  
I want my game to have a lot of interconnecting systems: you touch one in one place and result is echoed through others.  
[?] means that there will be a link to this game concept after writing it down  
Systems:   
Trade, economy:    
[Trade and exchange](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#4-trade) are ones of pillars of most societies. Society in my game consists from [characters](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#1characters): colonists that came to the island with a goal to become richer, powerful and doing their own stuff in attempts to reach their goals. Like for any other society it would be logical for them to engage in trading with each other. Via trading they accumulate wealth, that they are spending on their **needs**. For example: a hunter hunts on rats, brings meat back to colony, sell it on [market](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#4-trade), get **money**[?] and spend them on buying processed food in a tavern since it's more efficient to do than preparing meat himself: he lacks needed **experience**[?], **theory**[?] and **skills**[?] to prepare something comparable. As seen from this toy example skills distribution will highly influence economy and vice versa: in a city with too many hunters newcomers would be more likely to learn cooking skills. Trade is happening at [markets](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#4-trade) and [market](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#4-trade) owners take a bit of **money**[?] in form of **taxes**[?]: it leads to huge profits and these characters are **[interested]**[?] in more global things like improving [infrastructure](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#31-cells), **inviting**[?] foreign traders and colonists while spending their money on it. All this leads to a [development](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#31-cells) of a colony (in ideal world). 


## 1)CHARACTERS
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





## 4) trade  
trade is performed on  
### 4.1) goods market
bulk (food, magic reagents) trade  
### 4.2) items market
unique items (weapon, armour) auction-like trade  
### 4.3) character to character exchange:
everything  


## 5)Battle
