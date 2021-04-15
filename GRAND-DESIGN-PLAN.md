1. [Introduction]  
2. [What do i want](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#what-do-i-want)  
3. [Systems](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#systems)  
3.1. [Trade, economy](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#trade-economy)  
3.2. [Skills system](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#skills-system)  
3.3. [Characters](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#characters)  
3.4. [Factions](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#factions)  
3.5. [Map](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#map)  
3.6. [Trade](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#trade)  
3.7. [Battles](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#battle)  
3.8. [Quests](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#quests)  
3.9. [Inventory](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#inventory)  
3.10. [Damage](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#damage)  
3.11. [Exploration](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#exploration)  
3.12. [AI](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#ai)  
3.13. [Status](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#status)  
3.14. [Crafting](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#crafting) 

***

***

***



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

***

# WHAT DO I WANT:      

I want my game to have a lot of interconnecting systems: you touch one in one place and result is echoed through others.  
[?] means that there will be a link to this game concept after writing it down  



***



# Systems:   
## Trade, economy:    
[Trade and exchange](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#trade) are ones of pillars of most societies. Society in my game consists from [characters](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#characters): colonists that came to the island with a goal to become richer, powerful and doing their own stuff in attempts to reach their goals. Like for any other society it would be logical for them to engage in trading with each other. Via trading they accumulate wealth, that they are spending on their **needs**. For example: a hunter hunts on rats, brings meat back to colony, sell it on [market](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#goods-market), get **money**[?] and spend them on buying processed food in a tavern since it's more efficient to do than preparing meat himself: he lacks needed [experience, theory and other skills]() to prepare something comparable. As seen from this toy example skills distribution will highly influence economy and vice versa: in a city with too many hunters newcomers would be more likely to learn cooking skills. Trade is happening at [markets](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#trade) and [market](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#trade) owners take a bit of **money**[?] in form of **taxes**[?]: it leads to huge profits and these characters are **[interested]**[?] in more global things like improving [infrastructure](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#cells), **inviting**[?] foreign traders and colonists while spending their money on it. All this leads to a [development](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#cells) of a colony (in ideal world). 





***





## Skills system:
[Characters](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#1characters) would have very diverse options to develop themselves. Skills vary from grounded economic-related: cooking, tailoring to very "fantasy" like magic ones. Skills have two sides: practice that improves with your mileage and theoretical that you learn from [teachers](?)[?]. Also there are "non-scalar" skills, called as perks: they are giving some fancy options like increasing your magic [damage](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#damage) when your [rage](?)[?] is high. Battle skills are a bit detached from simulation if you compare them with economical ones: but being strong unlock other ways to interact with world systems, like [guarding]()[?] city or caravans or raiding various [factions](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#factions)  

Here i will try to make a list of skills that will give a general idea of what will be here and what kind of synergy you could use:   
Most of skills are just increase of success chance to do a thing and making it less [stressful](?) 

### Production:
* cloth production - unites tailoring and leather making
* enhancement - improving equipment with [magic stuff](?)[?]

#### perks:
* rough enhancement - you get 100% increase of enhancement power and +20% chance to break item during it.
* enraged power - (([rage](?)[?].value - 50) * 2)% increase of enhancement power 

### Collecting raw materials:
Input points of goods into economy.
* skinning
* extraction of [magic stuff](?)
* disenchantment

### Melee skills:
* polearms
* one-handed

#### perks:
* charge - unlock [ability](?)[?] to charge at enemy, that adds 20 rage and deal a bit of damage to the enemy
* can i use it as a magic staff? - polearms with "power battery" enhancement increase your magic damage

### Magic skills
* magic mastery

### Battle skills:
* rage control
* blocking
* evasion

#### perks: 
* i am a bit angry - [rage](?)[?].target increases by 20

As you can see, unleashing your [rage](?) and getting corresponding perks could lead to quite powerful results: you can [craft](?) much more powerful [items](?) at some price: you need to be [enraged](?) to make the best out of this and some perks could make it easier to maintain this status. Making a lot of powerful perks like this could lead to interesting builds (but of course someone will find the optimal one and everyone will use it)



***




## CHARACTERS  
Characters would be the base of a game. They [trade](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#trade-economy) with each other, compensating or gaining advantage of their [skills](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#skills-system). They [fight][battle system link?] and help to grow influence of their [factions](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#factions). They interact with [cells](https://github.com/ineveraskedforthis/2/wiki/GRAND-DESIGN-PLAN#cells) to get raw resources and [engage in crafting][crafting description link] to process them.

### stats:
**phys/magic powers**: direct increase of a damage, base ability to use some stuff: weak char will be very slow and inaccurate with a giant hammer  
**hp**: abstracted way to show character's health  
**rage stress blood**: three main battle characteristics, influence accuracy and have possible synergy with skills    
**hp, rage, stress rage targets** values toward which they will converge (influenced by perks, traits)  
**AI**: [link]  
**stash** - [link] 
**stash** - [link]  
**equip** - [link]  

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



***



## Factions  
Factions are unions of agents  
They can have influence in areas  
Characters have reputations with factions  
They have leaders that can give out quests with reputation reward.  
Factions can convert cells.  
I don't really plan to work on them in this iteration, just to introduce  so I would force myself to stop there and to not write down my ideas here for them yet.

Examples:   
faction of colonists - produce food, hunt in steppes, convert wild -> rural -> urban
faction of mages - enchant weapons, buy food, sell magic stuff  
faction of steppe rats - attack colony, harm infrastructure  


***


## Map  
### Cells  
Cells are the smallest part of a map; they represent position of stuff on a map.  
Cells have following properties:  
have markets?  
access to water: probability to get water  
prey availability: probability to get meat  
local forests: influences ability to get wood here  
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




### Areas  
Areas are collections of cells.  
Area store local influence of factions.  
Influence of factions decide which enemies and how much you could meet here.  
Influence of various factions performs various continuous changes to cells.  



***



## trade  
trade (exchange of ingame items) is performed on 

 
### goods market
Bulk (food, magic reagents) trade.  
You can sell and buy items in bulk here or place orders on it. It works like: There are two position on market:  
3 meat units from hunter for 9 gold  
12 meat units from butcher for 10 gold  
You want to process 10 units of meet into some amount of food units. So you place order to buy 10 meat: system automatically try to calculate how much money you would need to spend optimally: it would be 3 * 9 + 7 * 10 = 97 gold. After submitting trade order your savings will be reduced. If you would have not enough money to buy, you would buy only the amount you can afford.  
What would happen if there would be no butcher agent:  
Usually you would buy 3 meat units for 27 gold and that's all. But there would be an Advanced Trading tab with additional options that will allow to also create order "I want to buy also 7 meat for *some amount*" where *some amount* is specified by you.  
Notice that there could be a fee taken by a local market owner per unit traded.


### items market
Unique items (weapon, armour) auction-like trade.  
How it's working: you have some item that you have no use of. You go to cell with market and create a position on local item market tab of trade window where you place your item and set asking price. After that anyone with access to market can place their bids on it. After some time, highest bidder will receive an item. Also this someone could use "buy out" option if you would specify buy out price.


### character to character exchange:
Everything. Will be not used by non player characters. I think.  
If you had found some other player character in local cell, then you could offer him a trade: a window with two tables pops up and you move some of your items to this table and a button that locks your ability to place items. After both parties pressing their buttons the trade finishes.



***



## Battle
Characters could fight each other in top view turn-based battles.  In essence characters could move, attack each other with simple attacks, use skill targeted on a point of ground or toward enemy or flee from it. I want character's skills and items to influence following things:  
* How often they make their moves: some kind of "initiative" from other games.
* How many actions they can do per turn: how far they can move or how many attacks they can make per turn. Some kind of "speed"
* Accuracy: some attacks can miss due to lack of skill or some character trait.
* Blocking: character could block enemies' attacks while sacrificing some amount of "speed"
* What they can actually do: mage would *usually* not charge effectively toward enemy and warrior will not be casting spells he does not know.




***

## Quests
Important characters like faction leaders can issue quests to other characters.  
Quest is essentially an automated exchange: you give quest giver 10 rat hides and get some money and reputation in exchange.  
Goal of making quests are:
* earning money while not having access to market
* earning reputation to get access to markets controlled by a faction
* goal of quest is usually something connected to current problems of local faction: for example, colonists are having problems with rat attacks at start of a game and their leaders give out rat hides quests expecting other characters to exterminate rats to get money and lessening a problem for a faction.  
 
I am not sure what I should do if someone eradicates all rats and want to turn his hides in but faction leader does not care about hides anymore because problem is already eliminated. But it sounds quite hilarious so i guess i will leave it as is. Possible solution would be making some "permanent" quests that give only a bit of reputation for signature items of enemy factions and "current" quests that give okay reward but only for problems that exist now.  

Another challenge would be balancing npc ai so they would not be too passive (npc would become too irrelevant and world would be quite boring) or too active (a game will progress too fast even without any player logging in. But it's not that bad, even sounds cool as a tool to show that the world is not revolving around players and is quite alive). But this is a topic for an another discussion.


***

## Inventory

### Money
They would be quite simple: every agent will have some "current savings" and could transfer them to others. Savings can't go below zero. Usually i will try to ensure that all exchanges will happen when both agents are in same cell, but could not manage to do it in every case, so expect some teleportation. Unlimited storage.  

### Stash
Stash represent stash of bulk items that agent or character has, like food, meat, tools, etc. Can transfer to other stashes. Items stored as their amount, amount can't go below zero. Some teleportation could happen. Storage is unlimited.  

### Equipment, backpack.
Some items could not be represented in bulk. Like [daemonic double fire enchanted mace of madness]. For them you will have a special storage: backpack. They usually could be equipped on you.  

### Magic items.
Items that you store per item, not in your stash can have special modifiers: known as affixes in other games. Items can modify damage or your stats but never your innate skills. So they could give you [+10% chance to prepare food successfully] but not [+10 cooking skill]. Most of affixes are battle related though: something like: [+10 rage per turn, +10 rage per hit, +80 stress per turn, +100 fire damage]. As you can see, these modifiers are quite unpleasant, powerful modifiers by design would be dangerous both for users and his enemies until he get perks that could negate them.


***


## Damage
Damage exist as complex object: It's created at first from weapon stats and then modified by character skills:
Example would be a damage object with [10 fire damage, 10% evasion chance, 10% double damage chance]. Final implementation of damage dealing is to be decided but current plans are: check for evasion, check for block, check for crit, deal damage.


***


## Exploration
Exploration would be very basic: every character stores his "explored areas" and add another to list when visiting it first time. Exploration could be connected to the sense of progress as you learn about new locations 


***


## AI
if it's an npc, then it will have non-dummy AI object connected to it, that will decide what the character should do. This is how npcs behavior on world map would be represented. How it would look like:  
Character assigned one of several AI archetypes that follow a set of very simple rules. For example, let's look at Hunter archetype:  
1) Have meat? Return to market, sell it.  
2) In city and have money? Buy food, get sleep.  
3) There are many rats in city? Go hunt and sell.  
4) Otherwise: Go hunt outside.  

This AI is very straightforward and simple. But i expect that if you put a lot of agents with simple AIs, mix them up with players, add some agents with more complex logic, the result would be quite interesting.  



Example of "more complex AI" would be AI of faction leaders:  
1) Generic "satisfying your needs" step.   
2) If have enough money (savings > warchest + upgrade price), improve one of faction territories.  
3) If one of territories has high enemy faction influence: issue a quest for this faction signature item.    



Of course AI should decide how to price items it wants to sell. My plan is tracking "local price beliefs" for each market: how big is an average price of some item type during last N trades. It will give some sane base number X for agent to decide his trade goods price. Then the decision making process is something like:  
1) If there are a lot of same items sold currently: sell for X - 1   
2) If no one is selling this item: sell it for X + 1   
I can see some balancing problems with this type of price deciding but i need all other system in place to start balancing it.


***


## Status
### Rage
Rage is how angered you are. It rises in a battle or because of some items/skills. You can get rid from it with simple waiting. Usually, it's just lower accuracy: you lose 0.005 chance to hit per rage point, so full rage bar (100) will half your accuracy. 

### Blood
Blood is some magic nonsense i made along the way. Island is a very strange place and creatures blood is extremely sticky when you are covered by it. Basically, it's the same as rage: lowers accuracy and speed but connected with more magic related skills and perks. Another difference is that you need some source of water to clean up, waiting will not help.

### Stress
Stress is how mentally tired you are. You rise stress with doing hard (travelling, crafting, fighting) or unpleasant things. You lower it with doing things your character like. What exactly is unpleasant and what exactly pleases you is decided with your traits/perks. At 100 stress character is dying.


***


## Crafting
Crafting is heavily tied to skills. At 0 skill you have no chances to make anything related to this skill. At 100 skill you can make it always.
Crafting is very simple, there are no minigames, it's just a pressing of button to attempt converting one type of goods to other. Except magic items related crafting: you would need to also select related item. Examples:  
meat ->> food  
leather ->> clothes  
Unsuccessful crafting rises your stress level much faster than successful one.