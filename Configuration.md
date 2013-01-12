This article is strictly for the configuration of the individual game components.

For map configuration stuff, see [[Map Configuration]].

# Cutscenes
These are located in `data/rpg/games/%GAMEDIR%/cutscenes`.

As they are technically not part of game configuration, consult [[Cutscenes]] if you require more information.

# Table of Contents
* [Important Notes](#notes)
* [Base](#base)
	* [Game Configuration File](#game-conf)
* [Statics](#statics)
	* [Globals](#globals)
	* [Tips](#tips)
	* [Categories](#categories)
	* [Merchant](#merchant)
	* [Scripts](#scripts)
	* [Particle Effects](#effects)
	* [Status Effect Groups](#statuses)
	* [Ammo types](#ammo)
	* [Factions](#factions)
	* [Mapscripts](#mapscripts)
	* [Recipes](#recipes)
	* [Player](#player)
* [Dynamics](#dynamics)
	* [Items](#items)
		* [Uses](#uses)
	* [Critters](#critters)
	* [Obstacles](#obstacles)
	* [Containers](#containers)
	* [Platforms](#platforms)
	* [Triggers](#triggers)


***

<div id="notes" />
# Important Notes
Several of the items below refer to various types and flags, the enumerations are reproduced in full inside `data/rpg/enums.cfg`, and are also presented here for convenience. Those provided in the file are mostly guaranteed to be up-to-date, and you should make a conscientious effort to use them to avoid using unmanageable magic numbers.


As for querying the values for the various slots, earlier revisions defined supplementary commands with a `_get` suffix to retrieve and query them. They've been deprecated and in the case of Lamiae, removed.

They've been altered to function similarly to variables, for example, `echo $r_char_mdl` will print the selected character object's model, and `r_char_mdl` will print it to screen using the standard means for variables.

The old deprecated form would look as such: `echo (r_char_mdl_get)`


The slot definitions will also contain annotations inside braces and square brackets, the annotations are as follows.

	{INT}[0...10]  - Integer type with a range of 0 to 10
	{FLOAT}[0...1] - Floating point with a range from 0 to 1.
	{BOOL}         - Alias for {INT}[0...1]
	{STRING}       - A string
	{*RO}         - A read only variant of the above

For those that specify a lower case string as a limit, the respectively named static is used as the limiter

<div id="base" />
# Base

The base configuration file is a file of the same name as the game's directory, ie

	data/rpg/games/%GAME%.cfg    <-- This is your game's main configuration file
	data/rpg/games/%GAME%/       <-- This is where your game lives.

<div id="game-conf" />
## Game Configuration File
The game configuration file is located inside `data/rpg/games`, Lamiae scans this directory to look for .cfg files, these files are used to generate the list of available games, so in essence, this file is required to allow Lamiae to acknowledge the existence of your game.

As for what this file contains, it contains the setup needed for your game. You define the game's version, the last version it's compatible with, you define the default HUD, and you associate maps with mapscripts and mapflags, otherwise they will default to scripts and flags of 0. Script 0 is a dummy script, it's a null script that does nothing by default, and a mapflag setting of 0 grants no extra properties to the map itself.

#### Commands
##### r_preparemap

	r_preparemap map script [flags]

Map names a map to which the new script and flags are to be associated with, these can be changed mid-game. The values from the savegame itself will override those you've defined in here.

Script refers to the index of a Mapscript, see Mapscripts below for details.

Flags refers to specific map flags, which grant unique properties to the map. They are as follows. They can be added together with a bitwise-or, ie `(| $MAP_FLAG1 $MAP_FLAG2 ...)`. The available flags are reduced below

	MAP_VOLATILE  - The map's status isn't permanent, the map is cleared when the player leaves, and re-instantiated when entered. The map's state will still persist across savegames.
	MAP_NOSAVE    - Inhibits saving on the map
	MAP_NOMINIMAP - Reduces the functionality of the minimap to that of a compass.

### Variables
##### gameversion
Defines the version of your game, you should increment this as you add additional features to you game, or pushed changes that are no longer compatible with previous versions.

##### compatversion
Defines the last version of your game in which savegames are considered compatible. If the gameversion of the game inside the savegame file is older than game version, a series of `import #` signals are sent out to update it to the latest version.

<div id="statics" />
# Statics
Statics are loaded once and the data stored in memory. Unlike dynamics, there can be no gaps between definitions. Even if it null, it must exist, otherwise this is a fatal error and terminate the game abruptly.

For example, the sequence `1.cfg 2.cfg 3.cfg 5.cfg` has two gaps, it has no 0, nor a 4; counting starts from 0. Lamiae will warn you about both before it aborts loading the game.

In addition, you may use hexadecimal numbers and octal numbers, respectively by prefixing the number by `0x` or `0`, for example, `0x000F.cfg`, and `0x0010.cfg` will be interpreted as 15 and 16 respectively.
It is an error to utilise a duplicate number slot, albeit not a fatal one, eg `7.cfg` `07.cfg` `0x7.cfg` all occupy slot 7, loading will continue as normal and errors will be raised.

It is advised that you stick to decimal, and that you do **NOT** under any circumstances use leading 0's.

Also, there is no guaranteed order of loading for these definitions, they are loaded as they are seen on the filesystem itself.
For example, consider the following debug output

	DEBUG: executing data/rpg/games/default/scripts/12.cfg for index 12
	DEBUG: idx = 32, vector has 13; expanding if necessary
	DEBUG: executing data/rpg/games/default/scripts/32.cfg for index 32
	DEBUG: idx = 24, vector has 33; expanding if necessary
	DEBUG: executing data/rpg/games/default/scripts/24.cfg for index 24
	DEBUG: idx = 27, vector has 33; expanding if necessary
	DEBUG: executing data/rpg/games/default/scripts/27.cfg for index 27
	DEBUG: idx = 6, vector has 33; expanding if necessary
	DEBUG: executing data/rpg/games/default/scripts/6.cfg for index 6

Here we can see that the scripts are loaded in a seemingly random order, first loading 12, then 32, then 24, 27 and finally 6, with the rest following.

If Lamiae crashes or fails to return to the main menu, this is a bug, report it.

**NOTE:** The categories of the statics below are sorted in the order in which they are evaluated.

<div id="globals" />
## Globals
These are defined in variables.cfg using `r_global_new`.

For more information, see [[Scripting]]

<div id="tips" />
## Tips
These are defined in tips.cfg.

The contents of this file are a series of `r_tip_new` invocations, which register various generic tips to display during the otherwise quick loading process. It's likely that these would go by far too fast to read, so the selected one is also printed to the console.

#### Commands
##### r_tip_new string
Registers a new tip.

<div id="categories" />
## Categories
These are defined in categories.cfg, and these hold the various used defined item categories.

#### Commands
##### r_cat_new string
Registers the new category and returns its index, it is recommended that you alias these. eg...

	cat_pot = (r_cat_new "Potions")

##### r_cat_get idx
Returns the category name of the given index

<div id="merchant" />
## Merchant
#### Commands
##### setrate category buy-rate sell-rate
#### Slots
##### currency {INT}[0...0xFFFF]
##### credit {INT}[0...0xFFFFFF]

<div id="scripts" />
## Scripts
#### Commands
##### r_script_node name text responses
This is part of the dialogue subsystem.

See [[Scripting]] for more information.

##### r_script_signal signal script
##### r_script_signal_append signal script
`r_script_signal` will overwrite all the script associated with the selected signal. `r_script_signal_append` will add an auxiliary script to execute when the signal is called.

For more information about signals and how they work, consult [[Scripting]] for further details.

<div id="effects" />
## Particle Effects
#### Slots
##### r_effect_flags {INT}[0...FX_MAX]

	FX_DYNLIGHT   - Enables/disables the use of the light fields.
	FX_FLARE      - Generates a lens flare based on the light values.
	FX_FIXEDFLARE - Generates a fixed-size lens flare based on the light values.

##### r_effect_decal {INT}[-1...DECAL_MAX]
##### r_effect_mdl {STRING}
##### r_effect_spin {FLOAT}[-100...100] {FLOAT}[-100...100] {FLOAT}[-100...100]
##### r_effect_particle {INT}[0...PART_LENS_FLARE]
##### r_effect_colour {INT}[0...0xFFFFFF]
##### r_effect_fade {INT}[1...120000]
##### r_effect_gravity {INT}[-10000...100000]
##### r_effect_size {FLOAT}[0.01f...100.0f]
##### r_effect_lightflags {INT}[0...7]
##### r_effect_lightfade {INT}[0...120000]
##### r_effect_lightradius {INT}[16...2048]
##### r_effect_lightinitradius {INT}[16...2048]
##### r_effect_lightcol {FLOAT}[-1...-1] {FLOAT}[-1...-1] {FLOAT}[-1...-1]
##### r_effect_lightinitcol {FLOAT}[-1...-1] {FLOAT}[-1...-1] {FLOAT}[-1...-1]

<div id="statuses" />
## Status Effect Groups
#### Commands
##### r_status_num_effect
##### r_status_get_effect idx
##### r_status_addgeneric type strength duration variance
The type is to be one of the following aliases

	STATUS_HEALTH
	STATUS_MANA
	STATUS_MOVE
	STATUS_WEIGHT
	STATUS_CRIT
	STATUS_HREGEN
	STATUS_MREGEN

	STATUS_STRENGTH
	STATUS_ENDURANCE
	STATUS_AGILITY
	STATUS_CHARISMA
	STATUS_WISDOM
	STATUS_INTELLIGENCE
	STATUS_LUCK

	STATUS_ARMOUR
	STATUS_DIPLOMACY
	STATUS_MAGIC
	STATUS_MARKSMAN
	STATUS_MELEE
	STATUS_STEALTH
	STATUS_CRAFT

	STATUS_FIRE_T
	STATUS_WATER_T
	STATUS_AIR_T
	STATUS_EARTH_T
	STATUS_ARCANE_T
	STATUS_MIND_T
	STATUS_HOLY_T
	STATUS_DARKNESS_T
	STATUS_SLASH_T
	STATUS_BLUNT_T
	STATUS_PIERCE_T

	STATUS_FIRE_R
	STATUS_WATER_R
	STATUS_AIR_R
	STATUS_EARTH_R
	STATUS_ARCANE_R
	STATUS_MIND_R
	STATUS_HOLY_R
	STATUS_DARKNESS_R
	STATUS_SLASH_R
	STATUS_BLUNT_R
	STATUS_PIERCE_R

	STATUS_STUN
	STATUS_SILENCE
	STATUS_DOOM
	STATUS_LOCK
	STATUS_MAGELOCK
	STATUS_DISPEL
	STATUS_REFLECT
	STATUS_INVIS

##### r_status_addpolymorph model strength duration variance
##### r_status_addlight red green blue strength duration variance
##### r_status_addsignal signal strength duration variance
##### r_status_addscript script strength duration variance
#### Slots
##### r_status_friendly {BOOL}
##### r_status_icon {STRING}
##### r_status_name {STRING}
##### r_status_description {STRING}

<div id="ammo" />
## Ammo types
#### Commands
##### r_ammo_add_item idx
##### r_ammo_num_item
##### r_ammo_get_item idx
#### Slots
##### r_ammo_name {STRING}

<div id="factions" />
## Factions
#### Commands
##### r_faction_set_relation faction friendliness
##### r_faction_get_relation faction
#### Slots
##### r_faction_name {STRING}
##### r_faction_logo {STRING}
##### r_faction_base {INT}[0...100]

<div id="mapscripts" />
## Mapscripts
#### Commands
##### r_mapscript_signal signal script
##### r_mapscript_signal_append signal script
These work exactly like the script variants.

For more information about signals, consult [[Scripting]] for further details.

<div id="recipes" />
## Recipes
#### Commands
##### r_recipe_add_ingredient
##### r_recipe_add_catalyst
##### r_recipe_add_product
##### r_recipe_get_ingredient
##### r_recipe_get_catalyst
##### r_recipe_get_product
##### r_recipe_num_ingredient
##### r_recipe_num_catalyst
##### r_recipe_num_product
#### Slots
##### r_recipe_name
##### r_recipe_flags

	RECIPE_KNOWN  - Allows the player to craft the item.
	RECIPE_SINGLE - When true, this is a one-use recipe, using it means losing it.

<!--STATREQ(reqs) - TODO-->

<div id="player" />
## Player
The statistics of the player are defined in player.cfg. For details on configuring the player, see [Critters](#critters) in the dynamics section below.

<div id="dynamics" />
# Dynamics
The dynamics are effectively dynamic templates for the creatures they spawn. They are not cached, holes are therefore tolerated in the sequence. If a hole is encountered, an error is printed and the object is initialised using the default values.

<div id="items" />
## items
#### Commands
##### r_item_use_new_consumable
##### r_item_use_new_armour
##### r_item_use_new_weapon
#### Slots
##### r_item_name {STRING}
##### r_item_icon {STRING}
##### r_item_description {STRING}
##### r_item_mdl {STRING}
##### r_item_quantity {INT}[0...0xFFFFFF]
##### r_item_script {INT}[0...scripts]
##### r_item_category {INT}[0...categories]
##### r_item_flags {INT}[0...ITEM_MAX]

	ITEM_QUEST   - Identifies the item as a quest item.
	ITEM_CURSED  - Identifies the item as a cursed item, cursed items cannot be unequipped normally.
	ITEM_NATURAL - Identifies the item as a being part the creature, eg, a wolf's bite attack.
	ITEM_STOLEN  - Identifies the item as being obviously stolen.

##### r_item_value {INT}[0...0xFFFFFF]
##### r_item_maxdurability {INT}[0...0xFFFFFF]
##### r_item_charges {INT}[-1...0xFFFF]
##### r_item_weight {FLOAT}[0...0xFFFF]
##### r_item_durability {FLOAT}[0...0xFFFFFF]
##### r_item_recovery {FLOAT}[0...1]

<div id="uses" />
### Uses
#### Commands
##### r_item_use_new_status status element multiplier
#### Slots
##### r_item_use_type {INTRO}
##### r_item_use_name {STRING}
##### r_item_use_description {STRING}
##### r_item_use_icon {STRING}
##### r_item_use_script {INT}[0...scripts]
##### r_item_use_cooldown {INT}[0...0xFFFF]
##### r_item_use_chargeflags {INT}[0...CHARGE_MAX]

	CHARGE_SPEED    - The charge magnifies speed of the projectile
	CHARGE_MAG      - The charge magnifies the magnitude of the effect
	CHARGE_DURATION - The charge magnifies the duration of hte effects
	CHARGE_TRAVEL   - The charge magnifies the lifetime of the projectile
	CHARGE_RADIUS   - The charge magnifies the area explosive effects will affect

***
In addition to the above, the following slots are also available for armour types.

##### r_item_use_vwepmdl {STRING}
##### r_item_use_hudmdl {STRING}
##### r_item_use_idlefx {INT}[-1...effects]
<!-- STATREQ(reqs) -->
##### r_item_use_slots {INT}[0...SLOT_MAX]

	SLOT_LHAND
	SLOT_RHAND
	SLOT_LEGS
	SLOT_ARMS
	SLOT_TORSO
	SLOT_HEAD
	SLOT_FEET
	SLOT_QUIVER

##### r_item_use_skill {INT}[-1...SKILL_MAX]

***
In addition to the above, the following slots are also available for weapon types.

##### r_item_use_range {INT}[0...1024]
##### r_item_use_angle {INT}[0...360]
##### r_item_use_lifetime {INT}[0...0xFFFF]
##### r_item_use_gravity {INT}[-1000...1000]
##### r_item_use_projeffect {INT}[-1...effects]
##### r_item_use_traileffect {INT}[-1...effects]
##### r_item_use_deatheffect {INT}[-1...effects]
##### r_item_use_cost {INT}[0...0xFFFF]
##### r_item_use_pflags {INT}[0...PROJ_MAX]
##### r_item_use_ammo {INT}[-3...ammotypes]
##### r_item_use_target {INT}[0...T_MAX]
##### r_item_use_radius {INT}[0...0xFFFF]
##### r_item_use_kickback {INT}[-0xFFFF...0xFFFF]
##### r_item_use_recoil {INT}[-0xFFFF...0xFFFF]
##### r_item_use_charge {INT}[0...0xFFFF]
##### r_item_use_basecharge {FLOAT}[0...100]
##### r_item_use_mincharge {FLOAT}[0...100]
##### r_item_use_maxcharge {FLOAT}[0...100]
##### r_item_use_elasticity {FLOAT}[0...1]
##### r_item_use_speed {FLOAT}[0...100]

<div id="critters" />
## Critters
#### Slots
##### r_char_name {STRING}
##### r_char_mdl {STRING}
##### r_char_portrait {STRING}
##### r_char_script {INT}[0...scripts]
##### r_char_faction {INT}[0...factions]
##### r_char_merchant {INT}[-1...merchants]
##### r_char_health {FLOAT}
##### r_char_mana {FLOAT}
##### r_char_base_level {INT}[1...1000]
##### r_char_base_experience {INT}[0...0x7FFFFFFF]
##### r_char_base_statpoints {INT}[0...500]
##### r_char_base_skillpoints {INT}[0...500]
##### r_char_base_strength {INT}[1...100]
##### r_char_base_endurance {INT}[1...100]
##### r_char_base_agility {INT}[1...100]
##### r_char_base_charisma {INT}[1...100]
##### r_char_base_wisdom {INT}[1...100]
##### r_char_base_intelligence {INT}[1...100]
##### r_char_base_luck {INT}[1...100]

##### r_char_base_delta_strength {INTRO}
##### r_char_base_delta_endurance {INTRO}
##### r_char_base_delta_agility {INTRO}
##### r_char_base_delta_charisma {INTRO}
##### r_char_base_delta_wisdom {INTRO}
##### r_char_base_delta_intelligence {INTRO}
##### r_char_base_delta_luck {INTRO}

##### r_char_base_armour {INT}[0...100]
##### r_char_base_diplomacy {INT}[0...100]
##### r_char_base_magic {INT}[0...100]
##### r_char_base_marksman {INT}[0...100]
##### r_char_base_melee {INT}[0...100]
##### r_char_base_stealth {INT}[0...100]
##### r_char_base_craft {INT}[0...100]

##### r_char_base_delta_armour {INTRO}
##### r_char_base_delta_diplomacy {INTRO}
##### r_char_base_delta_magic {INTRO}
##### r_char_base_delta_marksman {INTRO}
##### r_char_base_delta_melee {INTRO}
##### r_char_base_delta_stealth {INTRO}
##### r_char_base_delta_craft {INTRO}

##### r_char_base_fire_thresh {INT}[-500...500]
##### r_char_base_water_thresh {INT}[-500...500]
##### r_char_base_air_thresh {INT}[-500...500]
##### r_char_base_earth_thresh {INT}[-500...500]
##### r_char_base_arcane_thresh {INT}[-500...500]
##### r_char_base_mind_thresh {INT}[-500...500]
##### r_char_base_holy_thresh {INT}[-500...500]
##### r_char_base_darkness_thresh {INT}[-500...500]
##### r_char_base_slash_thresh {INT}[-500...500]
##### r_char_base_blunt_thresh {INT}[-500...500]
##### r_char_base_pierce_thresh {INT}[-500...500]

##### r_char_base_delta_fire_thresh {INTRO}
##### r_char_base_delta_water_thresh {INTRO}
##### r_char_base_delta_air_thresh {INTRO}
##### r_char_base_delta_earth_thresh {INTRO}
##### r_char_base_delta_arcane_thresh {INTRO}
##### r_char_base_delta_mind_thresh {INTRO}
##### r_char_base_delta_holy_thresh {INTRO}
##### r_char_base_delta_darkness_thresh {INTRO}
##### r_char_base_delta_slash_thresh {INTRO}
##### r_char_base_delta_blunt_thresh {INTRO}
##### r_char_base_delta_pierce_thresh {INTRO}

##### r_char_base_fire_resist {INT}[-200...100]
##### r_char_base_water_resist {INT}[-200...100]
##### r_char_base_air_resist {INT}[-200...100]
##### r_char_base_earth_resist {INT}[-200...100]
##### r_char_base_arcane_resist {INT}[-200...100]
##### r_char_base_mind_resist {INT}[-200...100]
##### r_char_base_holy_resist {INT}[-200...100]
##### r_char_base_darkness_resist {INT}[-200...100]
##### r_char_base_slash_resist {INT}[-200...100]
##### r_char_base_blunt_resist {INT}[-200...100]
##### r_char_base_pierce_resist {INT}[-200...100]

##### r_char_base_delta_fire_resist {INTRO}
##### r_char_base_delta_water_resist {INTRO}
##### r_char_base_delta_air_resist {INTRO}
##### r_char_base_delta_earth_resist {INTRO}
##### r_char_base_delta_arcane_resist {INTRO}
##### r_char_base_delta_mind_resist {INTRO}
##### r_char_base_delta_holy_resist {INTRO}
##### r_char_base_delta_darkness_resist {INTRO}
##### r_char_base_delta_slash_resist {INTRO}
##### r_char_base_delta_blunt_resist {INTRO}
##### r_char_base_delta_pierce_resist {INTRO}

##### r_char_base_maxspeed {INT}[0...100]
##### r_char_base_jumpvel {INT}[0...100]
##### r_char_base_maxhealth {INT}[0...100000]
##### r_char_base_maxmana {INT}[0...100000]
##### r_char_base_crit {INT}[0...100]
##### r_char_base_healthregen {FLOAT}[0...1000]
##### r_char_base_manaregen {FLOATT}[0...1000]

##### r_char_base_delta_maxspeed {INTRO}
##### r_char_base_delta_jumpvel {INTRO}
##### r_char_base_delta_maxhealth {INTRO}
##### r_char_base_delta_maxmana {INTRO}
##### r_char_base_delta_crit {INTRO}
##### r_char_base_delta_healthregen {FLOATRO}
##### r_char_base_delta_manaregen {FLOATRO}

<div id="obstacles" />
## Obstacles
#### Slots
##### r_obstacle_mdl {STRING}
##### r_obstacle_weight {INT}[0...0xFFFF]
##### r_obstacle_script {INT}[0...scripts]
##### r_obstacle_flags {INT}[0...OBS_MAX]

	OBS_STATIONARY - Prevents the obstacle from being pushable by the player.

<div id="containers" />
## Containers
#### Slots
##### r_container_mdl {STRING}
##### r_container_name {STRING}
##### r_container_faction {INT}[-1...factions]
##### r_container_merchant {INT}[-1...merchants]
##### r_container_capacity {INT}[0...0xFFFF]
##### r_container_script {INT}[0...scripts]
##### r_container_lock {INT}[0...100]
##### r_container_magelock {INT}[0...100]

<div id="platforms" />
## Platforms
#### Slots
##### r_platform_mdl {STRING}
##### r_platform_speed {INT}[1...1000]
##### r_platform_flags {INT}[0...PLAT_MAX]

	PLAT_ACTIVE - When on, the platform will move around to its defined route.

##### r_platform_script {INT}[0...scripts]
#### Commands
##### addroute from to

<div id="triggers" />
## Triggers
#### Slots
##### r_trigger_mdl {STRING}
##### r_trigger_name {STRING}
##### r_trigger_flags {INT}[0...TRIG_MAX]

	TRIG_INVIS - disables rendering for the trigger
	TRIG_TRIGGERED - the triggered state invokes playback of the trigger animation, and disables collisions.

##### r_trigger_script {INT}[0...scripts]
