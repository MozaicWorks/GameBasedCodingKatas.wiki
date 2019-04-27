# Game-Based Coding Katas

I like to practice software development using games. While there are a few coding katas based on games (for example Poker Hands or Tetris), I think we can come up with much more ideas.

The following list contains problems extracted from various games that allow for development of a kata or a family of katas. But first, let's look at a few general concerns.

**This is very much a work in progress; if you have any ideas please contribute - after all, this is a wiki.**

## General Concerns

Real time games require a timer. However, that timer is internal to the game; that is 1s in real life might not be 1s in a real time game.

All games have graphical displays and user interfaces. That's usually not important for coding katas; instead we want to model a specific algorithm that we can check using automated unit tests.

Some games require randomized inputs. To allow unit testing, dependency injection is needed (or setting the seed for your pseudo-random function). 

## Turn-Based Fighting

As seen in: Heroes of Might and Magic series, King's Bounty series.

### Brief description

This game is based around two armies fighting against each other, usually on a hexagonal grid. Each army is composed of multiple squads of units. Each unit has an attribute called "initiative" that defines the order in which the units play. Each unit has a number of action points that can be used for moving, picking objects, or attacking. Each unit has a few basic attributes: Life, Attack, and Defence. The units attack can be melee (in which case they need to be near an enemy squad when attacking) or ranged (in which case they need to be in range of the enemy squad to attack it). When a squad is attacked, the life of the units composing the squad decreases and units may die. If the squad is still alive after a melee attack, it counter-attacks.

### Additions to the basic game

To make the basic game more interesting, other features are often encountered. 

Heroes: heroes are usually not part of the army, and they can deploy spells.

Special attacking/counter-attacking behaviour: for example, some units cannot be counter-attacked, or they attack 2-3 neighbouring units instead of just one, or they automatically cast a spell when attacking. 

Special skills: for example, some units may have skills like running (aka temporary increase in action points), area attacks (eg. producing an earthquake on the battlefield that does damage). The special skills are limited in use; they either require a number of turns to recharge or can only be used a number of times during a fight.

Terrain: the map can have different dimensions, obstacles, neutral casters that randomly cast spells each turn, elevations etc.

### Notes for developing katas

The core of this game is the fight. It's therefore useful to remove all other concerns.

The hexagonal grid is difficult to implement - see [this series of articles](https://www.redblobgames.com/grids/hexagons/) if you're interested in this particular problem. To simplify, I would therefore use a normal 2D grid based on squares. A library may also be provided, but bear in mind that coordinates for hex grids are not obvious.

Path-finding is another concern. While a simple algorithm or A* can easily work, it's probably easier to remove the concern initially by using only ranged attacks or by placing the squads near one another (perhaps randomly?).

A formula for damage needs to be provided. Besides the actual formula, it's important to remember that damage is usually randomized in such games, often using a complex dice. Once again, implementing D12 or D20 may be a complex task in itself, and difficult to understand if you're unfamiliar with the concept. 

**TBD: Open Question to the reader: can you point me to a resource on how to build such formulas?**

### Kata Description

TBD


## Real-time automated fighting

As seen in: Age of Empires series, Starcraft series, Warcraft series, or other RTS games

### Brief description

This games is based around two armies fighting each other in real time, usually on a square grid. The army is formed of individual units. The units attack automatically when in range of the enemy. Each unit has attributes such as attack (that can be ranged or melee, and has a value determining the strength of the attack), attack speed (determining the rate of fire), armour (determining how much of the enemy attack gets through to life), and life. 

Since units attack each other in real time, a formula based on current life, current armour and enemy attack needs to be computed whenever the enemy fires to provide the new life. These computations run in parallel, since the player's units are also attacking the enemy.

### Additions to the basic game

In addition to the basic game, implementations often add features like:

Damage bonuses: units can be defined as part of different classes (eg. mechanical, biological, energy) and specific units have bonus damage against a specific class (eg. some energy units have 15% bonus damage against biological). These bonuses usually work in a rock-scissor-paper style.

Upgrades: units can have upgrades that enhance their live, armour or attack. 

Skills: units can have special skills that are limited in use (eg. need recharge or can only be used a specific number of times in the lifetime of the unit) and that temporarily enhance their live, armour or attack. An interesting example is "stim pack" from Starcraft / Starcraft II: a few biological units can activate this ability that reduces live but enhances speed and attack speed.

### Notes for developing katas

As for the turn-based fight game, the core of this game is the fight.

Path-finding may be a concern, especially when the armies are formed out of ranged and melee units. The ranged units will start firing once in range, while the melee units will struggle to get close to the enemy. A simple solution to this problem is to allow units to pass through each other.

Another aspect is the automatic picking of targets. Units can't (usually) attack every other unit, so they need to pick one; a simple solution is to pick at random, or to focus on the enemy unit with highest damage in range.

The interesting aspect of this problem is the parallel computation. I'm not sure how it's done in games like Starcraft, Warcraft or Age of Empires; I can imagine however using higher level functions and pure functions to actually run this in parallel. This approach seems unlikely in case of a real implementation since threads need to scale with the number of units in the two armies, but it's nonetheless a useful exercise.

**TBD: Open Question to the reader: any idea how the parallel fight is implemented in practice?**

### Kata Description

TBD

## Growing A Hero

As seen in: any RPG game, Warcraft 3

### Brief Description

This game is about a hero doing various actions in a game world to accumulate experience points. When a certain number of experience points is reached, the hero spends the experience in exchange of growing a level. The level increase grants action points that the user can spend on enhancing the hero skill, usually by gradually navigating an evolution tree.

Usually the experience required doubles for every level. That is, if 100XP is needed for level 1, usually level 2 requires 200XP, level 3 requires 400XP and so on. 

### Notes for developing katas

The core of this game is in the formulas for increasing experience and skill points. 

Usually the actions of the hero are fairly complicated in these types of games. They involve navigating a world, fighting, or finishing quests. 

To keep this simple, random experience can be "dropped" on the hero from time to time. 

To make things more interesting, one of the skills of the hero might be "learning", meaning how much XP it actually accumulates. For example, in the beginning the hero may get only 60% of the experience, and after upgrading the skill to the max, 150%. 

This kata can be combined with a quest kata.

### Kata Description

TBD

## Real-time resource gathering

As seen in: most RTS games

### Brief Description

This game is about gathering resources in real time, either by having a unit going to the resource, gathering the resource, and returning it to a gathering facility, or by planting a building that gradually gathers the resource in time.

If units are gathering the resource, the unit speed and the unit's gathering speed matter. In addition, the path the units take to the gathering facility is important, since the distance matters. Starcraft and Starcraft II made an interesting decision with respect to this: units can pass through each other when mining minerals (one of the resources from the game), but only two units can mine at one time any mineral patch. This reduces the path computation necessary, but it nonetheless limits the gathering speed for minerals.

If a building gathers the resources (or any other time-based mechanism - eg. a unit teleporting the resource in real time), then a time-based formula needs to be used to increase the resource count.

### Additions to the basic game

Often upgrades can be used to enhance the gathering speed of resources. When using units to gather, a unit speed upgrade may increase the gathering of all types of resources. Upgrades for gathering a specific type of resource may also be implemented; for example increasing the gathering speed for gold but not lumber. This second option is also useful when a building is used for gathering.

### Notes for developing katas

The core of this game is obviously the resource gathering part. This is either an event-based computation if using units or a time-based formula if using buildings.

With units, path finding may be an issue. As mentioned, this can be removed by allowing units to pass through each other.

If using mineral patches like Starcraft, the automatic picking of the mineral patch by a unit is a concern, especially when limited units can gather from a patch. 

While the time-based formula is simpler, the unit-based one is an interesting challenge, most likely requiring event-based design.


### Kata Description

TBD

## Production Chains

As seen in: Caesar, Pharaoh, Cleopatra, Anno 1800, other city builder strategy games, Factorio (with a twist since everything has to become automated)

### Brief Description

This game is about creating a production chain for a specific complex resource, using a number of raw materials and processing steps in separate buildings.

The simplest chain requires only one raw material and one building. For example, to produce pottery in Pharaoh one needs: clay from a clay pit and a Pottery building.

However, chains can grow to higher and higher complexity. You could imagine for example producing ships that require steel plates coming from a furnace using iron, wood boards coming from a sawmill that needs lumber, sails coming from a sail production center that needs linen produced in a linen factory that requires cotton.

Usually, games featuring production chain allow the user to pause, speed up, or slow down the simulation in order to get useful feedback when necessary.

### Notes for developing katas

The core of this game is the formula for resources needed and production speed for each resource. For example, a piece of pottery may require 10 clay. 1 clay is produced in 0.1s, and 1 pottery in 0.5s. This means that the most efficient chain has 10 clay pits per pottery building, resulting in a piece of pottery every 0.6 seconds (if we ignore travel time).

We can easily add distance into play. For example, if the distance between the 10 clay pits and the pottery is 10 squares, and the delivery speed is 1 square / 0.1s, we get 1 pottery in 1.5s instead.


### Kata Description

TBD