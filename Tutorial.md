This is a small tutorial to run you through the basic process of using Lamiae and getting up to snuff. The complete product is avvailable in the lamiae repository under `games/default`.

We would strongly advise that you take a few moments to grab a decent text editor before proceeding, at the very least it should feature split views and allow you to easily manage hundreds of text files, some of which have identical names.

Being familiar with [[Cubescript]] basics is also recommended.


# Stage 1 - Setup

The first step of making any games with lamiae is to configure and set up the initial skeleton. Out of the box, lamiae provides one that is almost ready for immediate use.

Inside the `games/` subdirectory, you should see a folder named `base`, duplicate this folder under the name `tutorial`. Inside the tutorial directory you'll see a file names `base.cfg`, move this up one directory name this after your game, in this case it should be `tutorial.cfg`.

When done, open up tutorial.cfg in your text editor, it should look like this.

	loopfiles f (datapath tools) cfg [
		include (concatword tools/ $f)
	]

	//this is an example CFG, you define various properties of your game module here

	//These lines allow you to prepare a map and assign a script to it
	r_preparemap map script flags

	//This designates the first map to be displayed in a session for most normal games.
	//This can be bypassed in 2 ways
	//1) a save game is loaded
	//2) a map was designated immediately after newgame, via either /map or /newmap
	firstmap map

	//No game is perfect, use this to designate your game's version - INTEGERS ONLY
	gameversion version

	//Sometimes fixes break things, use this to denote the last version of your game saves will be compatible with
	compatversion version

	// Friendlyfire protection level
	// 0 - no protection
	// 1 - attacker is protected from himself
	// 2 - all critters in the same faction are protected from the other
	// 3 - all friendly critters (like > 50) are protected from each other
	friendlyfire 1

	//load the default HUD
	exec config/rpg/hud_standard.cfg

We'll need to modify several things here, let's go over the pieces

	loopfiles f (datapath tools) cfg [
		include (concatword tools/ $f)
	]

This is a little script to load up all scripts inside `tutorial/tools`, by default this loads up a script that controls the levelling process. We'll worry more about this later, if you wanted to replace the levelling system with a raise-by-use system, this is where you'd start.

	r_preparemap map script flags

Readying a map like this is required to interact with it via script in any way. This is done implicitly if the map is loadded, albeit this meas it will use the null script and no special flags. The alternative is to use the `r_preparemap` command, this lets you set scripts and map flags.

	r_preparemap village null 0

For now, let's change it like so to prepare for stage 2.

	firstmap map

As per the description, this sets the initial spawn map for the player. Change the value to `village`

	gameversion version
	compatversion version

Change both of these to `1`. These values are primarily for savegames, the latter defines the oldest version that can be loaded, and is the basis for the "import" signals to apply patches to old instances to fix bugs.

After making these changes, we're ready to start making some stuff.

## Addendum

As you've assuredly noted, there are a great many subfolders inside "tutorial." Keep in mnid that lamiae won't pick up anything nested in additional subfolders. The structure of the folder should look a bit like this.

Each item has been annotated with its intended purpose.

	- tutorial
	|+ ammo             - For defining ammogroups, like arrows
	|+ critters         - For NPCs and monsters
	|+ cutscenes        - For the camera control aspect of cutscenes
	|+ effects          - For particle effects on weapons/projectiles
	|+ factions         - For factions, assigneable to NPCs and containers.
	|+ includes         - For scripts that are loaded via include inside the various definitions
	|+ items            - For defining items
	|+ maps             - For the actual .ogz maps
	|+ mapscripts       - For mapspecific scripts
	|+ merchants        - For merchant definitions
	|+ platforms        - For moving objects the player can interact with.
	|+ recipes          - For recipes, like turning a potato into a hash brown.
	|+ scripts          - For entity scripts
	|+ statuses         - For status effect groups
	|+ tools            - For utiltiy scripts like those that help manage day cycles
	|+ triggers         - For stationary objects the player interacts with
	|- categories.cfg   - For defining item categories, the defautls are usually enough for most.
	|- player.cfg       - The player's critter.cfg
	|- tips.cfg         - Contains tips that are displayed during loading screens
	|- variables.cfg    - Contains all global variables.

# Stage 2 - Populating

Just start up lamiae and load up the "tutorial" game, you'll be thrown onto an empty map. Just hit F1 and start editing, when you're done, hit T and type `/savemap village`. You can also do this from the Editing submenu. Note that Lamaie will try to save the map as "untitled" until you reload it.

I'd suggest laying out the village to meet the following parameters
* Surrounded by high-hills the player can't climb, with additional clip
* an exit on one of the directions with palisades.
* reserve a quarter of the map for a richer district
* for the rest, place
	up to 6 crop fields, at most 3x5 size 5 cubes in size.
	cover the rest with houses at mose 2x3 size 5 cubes in size
* For the rich quarter, up to 3x4 size houses, try to allocate half of it as a store.

Don't forget to place a playerstart entity! Once you're ready to proceed, continue on. You don't need to make anything fancy, but at the very least, you should hollow out the homes and place a few light sources.


We're going to start off by adding a bunch of peasants to our stock fantasy town. But first, a few notes regarding the process of adding them to the actual map.

First off, you don't need to pause your game, or even quit lamiae to mess around with your game files, just alt-tab out and tweak to your heart's content.

Secondly, when a newgame is started, lamiae does what is known as the "statics configuration phase", this means all static items, according to [[Configuration]] are loaded and cached for the session. You can force a reload of these any time by using the `r_rehash` command. You should make sure your map (and maybe your game) is saved before you use this command.

Thirdly, dynamic items, any changes to the configuration file will have an immediate effect on any new items that use it. If you're testing NPCs and triggers, you can simply toggle editmode on and off to make them respawn. If you don't like this behaviour, you can turn off `edittogglereset`. If you're testing items, eg a fireball spell, you might be better served by abusing the quicksave/quickload features bound to `F6` and `F9`. Keep in mind that any map changes will be lost when loading, so save your work beforehand!

Without further ado, let's create some peasants.

**factions/village.cfg**

	r_faction_name "Villagers"

First of all, we define a new faction for the villagers.


**critters/townsperson.cfg**

	r_char_faction village
	do [ r_char_colour @(loopconcat i 3 [divf (rnd 256) 255]) ]

	if (rnd 2) [
		r_char_name "Townsman"
		r_char_mdl [xonotic/ignis]
	] [
		r_char_name "Townswoman"
		r_char_mdl [xonotic/pyria]
	]


For now we'll just make some really basic dummy NPCs, we can script some behaviour later, and we will later replace some of them with more suitable NPCs.

This script file names the critter "Peasant", assigns it a random model from a selection of two, and gives it a random colorscale. This is mostly to give the random NPCs some differentiation.

To add the actual entity to the map, use the following commands

    /newent critter
    /spawnname townsperson

spawnname binds RPG spawn points to named types. You should see it rendering a "preview" of sorts at this point. If you didn't disable `edittogglereset`, going out of editmode should cause the actual entity to spawn.

For now, just copy paste this entity to populate the village.



Next up, we'll start to populate the crop fields, we'll start by defining a script that lets them be harvested. We'll use a local variable in the object itself named `crop` and give the player a random amount between 1 and 4.

**scripts/harvestable plant.cfg**

	// we explicitly set the interact signal
	r_script_signal "interact" [
		// we give whoever interacts with us between 1-4 items as defined in the "crop" local variable.
		r_additem actor (r_local_get self "crop") (rnd 5 1)

		// we then destroy it
		r_destroy self
	]

We'll define the first plant now, we'll make the first one "wheat."

Due to limited models at present, the ones we specify here should be considered placeholders.

**items/wheat.cfg**

	r_item_name "Wheat"
	r_item_icon "items/wheat"
	r_item_description "Freshly reaped wheat, not yet processed into grain."
	r_item_mdl hirato/box/standard
	r_item_scale .5
	r_item_category $cat_food

	r_item_weight .5

Now that the crop itself is defined, we'll define a the harvestable item itself

**triggers/wheat.cfg**

	r_local_set config crop "wheat"

	r_trigger_name "Wheat"
	r_trigger_script "harvestable plant"

	r_trigger_mdl "ahab/plants1/bush1"
	r_trigger_scale .3

We set the plant's properties here. `config` is a special immutable reference that is defined during the configuration phase, this reference is explicitly meant to be used to setup local variables on the object. Here we set the value of `crop` to `wheat`, which the `harvestable plant` script will use to give the player several units of wheat.

If you're anxious to test it out, you can play with the wheat like so.

	/newent trigger
	/spawnname wheat

This'll produce the harvestable plants.


Moving on, we'll define 5 more crops, exactly like the above.

You're welcome to define whatever other random crop you'd like to define instead.

**items/grapes.cfg**

	r_item_name "Grapes"
	r_item_icon "items/grapes"
	r_item_description "A juicy bunch of fresh grapes."
	r_item_mdl hirato/box/standard
	r_item_scale .5
	r_item_category $cat_food

	r_item_weight .5

**items/tomato.cfg**

	r_item_name "Tomato"
	r_item_icon "items/tomato"
	r_item_description "A tomato with deep red skin"
	r_item_mdl hirato/box/standard
	r_item_scale .5
	r_item_category $cat_food

	r_item_weight .5

**items/cabbage.cfg**

	r_item_name "Cabbage"
	r_item_icon "items/cabbage"
	r_item_description "A crisp head of cabbage"
	r_item_mdl hirato/box/standard
	r_item_scale .5
	r_item_category $cat_food

	r_item_weight .5

**items/apple.cfg**

	r_item_name "Apple"
	r_item_icon "items/apple"
	r_item_description "Who said apples grow on trees?"
	r_item_mdl hirato/box/standard
	r_item_scale .5
	r_item_category $cat_food

	r_item_weight .5

**items/strawberry.cfg**

	r_item_name "Strawberry"
	r_item_icon "items/strawberry"
	r_item_description "A plump little strawberry."
	r_item_mdl hirato/box/standard
	r_item_scale .5
	r_item_category $cat_food

	r_item_weight .1

With the items defined, we now turn to the plants. They are pretty much equal copy paste jobs to the above

**triggers/grapes.cfg**

	r_local_set config crop "grapes"

	r_trigger_name "Grapevine"
	r_trigger_script "harvestable plant"

	r_trigger_mdl "ahab/plants1/bush1"
	r_trigger_scale .3

**triggers/tomato.cfg**

	r_local_set config crop "tomato"

	r_trigger_name "Tomato Bush"
	r_trigger_script "harvestable plant"

	r_trigger_mdl "ahab/plants1/bush1"
	r_trigger_scale .3

**triggers/cabbage.cfg**

	r_local_set config crop "cabbage"

	r_trigger_name "Cabbage Head"
	r_trigger_script "harvestable plant"

	r_trigger_mdl "ahab/plants1/bush1"
	r_trigger_scale .3

**triggers/apple.cfg**

	r_local_set config crop "apple"

	r_trigger_name "Apple bush" // who said thye grow on trees? ;)
	r_trigger_script "harvestable plant"

	r_trigger_mdl "ahab/plants1/bush1"
	r_trigger_scale .3

**triggers/strawberry.cfg**

	r_local_set config crop "strawberry"

	r_trigger_name "Strawberry Bush" // who said thye grow on trees? ;)
	r_trigger_script "harvestable plant"

	r_trigger_mdl "ahab/plants1/bush1"
	r_trigger_scale .3

And with the plants defined, let's populate the farms. remember to first spawn a `trigger` entity and then use `spawnname` to set it to any of the 6 crops above, or if you've defined any of your own, those too.

Try not to overdo it. You should try to place them with a reasonable density, but not too dense. In the most extreme case, you shouldn't place too many more than 200 total. If you placed far too many, you can run the following one-liner to erase some of them at random: `entselect [ && [ =enttype trigger ] [ rnd 1] ]; delent`

If you're having framerate problems, you'll know you've overdone it.

## Addendum -- Regrowing

Not everyone desires limited resources. Take the "harvesting" gimmick up above, with a few small alterations to the script, we can allow it to regenerate after a period of time

	r_script_signal "spawn" [
		//we set a local variable here that lets us harvest it
		r_local_set self harvestable 1
	]

	r_script_signal "interact" [
		if (r_local_get self harvestable) [
			r_additem actor (r_local_get self "crop") (rnd 5 1)

			//disable action
			r_local_set self harvestable 0

			// 10 minute delay to regrow
			r_sleep 600000 [
				r_local_set self harvestable 1
			]
		]
	]

If you're doing this, you should consider changing the model or otherwise altering the appearance to signify when something has been harvested.

You can use r_select_* (where * is a type),if you want to use any and all of the configuration commands again.
This lets you change scripts, models, attributes; ANYTHING.

    r_select_trigger self [
      r_trigger_mdl "ahab/plants1/bush1_harvested"
    ]

## Addendum -- Spawn Commands

There is a second means of spawning entities in the world. It's more flexible and powerful, but it is also more tedious to set up, and in particular, it lets you summon more things after a map has been loaded.

The first component you need, is the presence of a `spawn` entity. As detailed on the [[Entities]] page, the entity is defined as follows

	spawn:
		attr1: Yaw
		attr2: Radius
		attr3: Tag

The yaw defines the yaw of any entities spawned at that spawn point, the radius defines a horizontal field in which the entity in question will spawn - the r_spawn commands let you spawn more than 1 entity at a time per spawn entity - and tag is used to identity the spawn entities to use for the spawn commands.

Unlike other entities that use tags, the spawn entities **allows for duplicates**.

The following commands are available

	r_spawn_container mapref tag name amount
	r_spawn_critter   mapref tag name amount
	r_spawn_item      mapref tag name amount quantity
	r_spawn_obstacle  mapref tag name amount
	r_spawn_platform  mapref tag name amount
	r_spawn_trigger   mapref tag name amount

if `amount` is 0, this activates a routine in which exactly one entity is spawned at each spawn point with a matching tag. Otherwise, the given amount is randomly divvied between all spawn points with a matching tag.

`r_spawn_item` also lets you define a quantity, this is the amount of items in each stack that spawns. eg `r_spawn_item curmap 0 coin 3 100` will spawn 3 stacks of 100 coins each. This is clamped to a minimum value of 1.

# Stage 3 - Crafting

The crafting system implemented by default in Lamiae is quite simple. It is a collection of 3 lists of items, 1) Ingredients 2) Catalysts, and 3) Products. Ingredients defines items that are consumed in the process, Catalysts define additional resources that are required to facilitate the reaction, and Products define the output.

For a rather silly and in-depth example, we can produce stew with a recipe like so.

	Ingredients
		5 Potatoes
		3 Onions
		2 Tomatos
		4 Carrots
		6 Chicken Meat
		2 Seasoning
		1 Gas Canister

	Catalysts
		1 Knife
		1 Cutting Board
		1 Pot
		1 Gas cooker

	Products
		8 Bowls of Stew
		1 Empty Canister

Recipes also have fields and flags, and allow you to set up stringent requirements

## Addendum -- Using in-world tools

There is currently no way to check for the presence of nearby items and triggers to eliminate catalyst requirements.

If you'd like to do something similar, instead offer crafting recipes via dialogue. You can still use recipes this way, you'll just need to make sure the recipe has the `RECIPE_KNOWN` flag set before you attempt it.

# Stage 4 - Trading

# Stage 5 - Weapons and Statusgroups

# Stage 6 - Monsters

# Stage 7 - Basic Quests and Updating my journal

## Addendum -- Quest design

Do not take these as examples of good quest design, most of them are obviously quite awful. But that's fine as the purpose is demonstrate the flexibility of the system and how to use it.

A well designed quest usually features some complixity, these tend to surface as alternative solutions, branching paths that play out differently depending on the player's play style, abilities and choices, and have consequences that affect future content.



If you're interested in getting started, you should consider playing/analysing older games and examining what worked there and didn't. You should also consider registering on an RPG enthusiast forum for the express purpose of discussing RPG design.

Or you can just do whatever, the important thing is that you practice.
