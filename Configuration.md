This article is strictly for the configuration of the individual game components.

For map configuration stuff, see [Map Configuration][Map Configuration].

# Cutscenes
These are located in `data/rpg/games/%GAMEDIR%/cutscenes`.

As they are technically not part of game configuration, consult [Cutscenes][Cutscenes] if you require more information.

# Base

The base configuration file is a file of the same name as the game's directory, ie

	data/rpg/games/%GAME%.cfg    <-- This is your game's main configuration file
	data/rpg/games/%GAME%/       <-- This is where your game lives.

# Statics
Statics are loaded once and the data stored in memory. Unlike dynamics, there can be no gaps between definitions. Even if it null, it must exist, otherwise this is a fatal error and terminate the game abruptly.

For example, the sequence `1.cfg 2.cfg 3.cfg 5.cfg` has two gaps, it has no 0, nor a 4. Counting starts from 0. Lamiae will warn you about both before aborting the game.

If Lamiae crashes or fails to return to the main menu, this is a bug, report it.

## Mapscripts
## Scripts
## Particle Effects
## Status Effect Groups
## Factions
## Recipes
## Ammo types
## Merchant

# Dynamics
The dynamics are effectively dynamic templates for the creatures they spawn. They are not cached, and as such having holes in the sequence is perfectly acceptable as it is impossible for them to generate fatal errors.

## items
### Uses
## Critters
## Obstacles
## Containers
## Platforms
## Triggers
