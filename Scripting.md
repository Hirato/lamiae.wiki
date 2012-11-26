This is about the scripting system surrounding the RPG subsystems of Lamiae, for a more general scripting guide, see [[CubeScript]].

# Signals

Signals are the heart and soul of the scripting system. Scripts define a great many signals, which are then implicitly called from the game, or explicitly by the game's creator. The signals can have almost any target, as these are used universally and all over the RPG subsystems.

Signals can be defined via the `r_script_signal` configuration command, as well as `r_script_signal_append` and both are in the form `command "signal" [body]`. For a more detailed explanation on defining signals, see [[Configuration]].

Defined signals when called in the order they're created, if for example I was to call a signal named "foo" and I define it once and appended twice. The initial declaration will be called, followed by the first appended, and then the second.

	//numbered in the order of execution.
	r_script_signal "foo" [ echo 1 ]
	r_script_signal_append "foo" [ echo 2 ]
	r_script_signal_append "foo" [ echo 3 ]



Arbitrary signals can be sent from the game at any time, via the command `r_signal`. This allows users to call and send any arbitrary signal to objects in the game world. The command is defined as follows...

	prototype:
		void sendsignal(const char *sig, const char *send, const char *rec, int prop);
		COMMANDN(r_signal, sendsignal, "sssi");

	script:
		r_signal "mysignal" source target 1

The parameters are in the order of the signal's name, who sent it (aka, the `actor` in the execution context), who will receive it, and a boolean which defines if it should propagate downwards.

The propagation goes in the order of `Map --> Entities --> Inventory/Equipment`.

## Reserved Signals

In addition to user defined signals, there are some reserved signals, these are called by the game itself over time and should not be used for user signals which do things like open doors when a quest get completed.

* spawn
* collide
* update
* ai update  (yes, there's a space)
* load
* attacksound (note, hack)
* level
* equip
* death
* hit
* interact
* import #

### Spawn

### Collide

### Update
This signal is sent at the start of every frame. You should avoid using this if at all possible due to the overhead cost of running complex scripts every frame.

### AI Update
This is a special, throttled version of the update signal specifically for AI. This is only sent to Critters who are alive, and this is throttled by the value of the variable, `r_aiperiod`.

`r_aiperiod` is a variable which defines the average time between invocations of the "ai update" signal, the default value is 100, and this translates to 50-150ms elapsing between updates.

This is meant to reduce the frequency of AI Updates especially as they're fully scripting and running this, even as bytecode, as some overhead.

### Load

### Attack Sound (hack)

### Level
This signal is sent to an entity as it levels up. This by default is used to print the specifics of the levelup (ie, which level and how many points are available for spending).

This can also be used to execute level up schemata, like those found in Arcanum.

### Equip

### Death

### Hit

### interact

### Import \#
This is a signal send to each and every map in turn when you load an old savegme from a previous game version. The purpose of this is to allow the game's maker to update the world state to let older savegames function, or to retroactively correct bugs and oddities.

\# refers to the gameversion that is being imported to the next revision.

For example, let's say my savegame was made for revision 1 of the game, and it has since advanced to revision 3 and maintained compatibility with revision 1. Upon loading the game, loading will succeed, and then it will send the signal "import 1" to everything, followed by "import 2".

# References

If signals are the heart and soul of Lamiae's RPG scripting subsystem, then references are the vital organs thereof.

Firstly, every reference is a list of 0 or more objects, and like loading models with multiple animations in the same file, `:` is used as the deliminator between the reference name and the index, ie `reference:id`. an easy way to write this in cubescript is as so, `[@[myref]:@id]`. If you desire to know how that works, consult [[CubeScript]].

Some commands work on the whole list, but these are the exception and limited to the command used to manage the lists. Others will in the absence of an index, assuming you meant to specify `:0`, aka the first atom in the list.

	This list is taken from src/rpggame/rpggame.h
	They are reproduced in data/rpg/game.cfg with the prefix, REF_

	T_INVALID
	T_CHAR
	T_ITEM
	T_OBSTACLE
	T_CONTAINER
	T_PLATFORM
	T_TRIGGER
	T_INV
	T_EQUIP (V)
	T_MAP
	T_VEFFECT (V)
	T_AEFFECT (V)

Just about anything in the RPG component can be set to a reference, a wide array of types are supported in a safe manner. Unfortunately some references are rather volatile, these are marked with `(V)` in the list above.

Volatile types can only persist for a single update at the very most whilst still guaranteeing safety. Keeping these any longer risks that we'll be referencing invalid memory or causing other problems and general havoc. References that are removed out of order are wiped from the reference tables, or rather, set to T_INVALID. If they naturally expire via the game's mechanisms, they are simply wiped at the end of the frame, which is generally a much cheaper solution.

In addition, only non-volatile references are saved to savegames.


The reference system is also stack based, the bottom/global stack has a total of 1024 buckets, whilst additional levels have 64 buckets, optimising Lamiae to work better with more items focused in the Global stack. Though 64 should be plenty for all purposes that involve manipulating the stack before reaching linked list speeds.

As a result of this optimisation, it mimics the behaviour of [[CubeScript]], which is to say that by default, new references are created in the global stack. New temporary references can be declared in the top-level stack by the use of the `r_local` keyword.

Both `r_ref` and `r_local` work identically to the `local` keyword, which is to say they both take a list of reference names, and then declare these in their respective positions. `r_ref` behaves somewhat oddly, it searches the whole stack for the given references before creating it in the global scope. For example...

	r_stack [
		r_local foo

		//foo was declared above, so it will do nothing there
		//but it will declare bar in the global scope.
		r_ref foo bar
	]

Invoking signals temporarily pushes the stack with the references "actor" and "self" put into the new level of the stack. And this introduces the novel idea of shadowing to the system. to demonstrate, the references marked with `--> ` will be the ones returned when they're searched for.

	Stack 0:
		--> player
		--> curmap
		--> hover
		foo

	stack 1:
		actor
		self
		--> foo

	stack 2:
		--> actor
		--> self

## Reserved References
The following are a list of references you should never set. This is currently not enforced. Changing these can have very ill side-effects and break your game. You may be able to recover by saving and reloading your game.

* player
* hover
* curmap
* self
* actor
* talker
* trader

## Managing the reference list

# Dialogue

# Command Reference

