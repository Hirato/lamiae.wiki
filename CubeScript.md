Lamiae inherits the scripting language as defined in cube 2, known as CubeScript. There are two very important things to note before getting started.

**Firstly**, Cubescript is incompatible with static word wrapping, a newline, as well as a `;` character denotes the end of a statement.

**Secondly**, your editor should be configured to open blocks via the characters, `[]()` on the **same** line. New lines are bad as they will terminate the statement and parse the contents of the brackets as a separate statement.

Whilst indenting doesn't matter to the parser, we would strongly advise using tabulators set to jumps of 4 spaces or higher.

If you're unfamiliar with CubeScript, I would also advise you to read this article a few times. Things do not progress from the most to least simple, though attempts were made to order them as such.

# Syntax Highlighting
A syntax highlighter is a really useful tool when writing code, and there are a few publically available for CubeScript.

1. Kate from KDE 4.10.x or newer.
	users of 4.9.3 or earlier can navigate to `Settings --> Configure Kate --> Open/Save --> Modes/Filetypes --> Download Highlight Files` to get updated highlighter files, including one for CubeScript
2. **TextMate, NotePad++, and SublimeText** users can get one from <https://github.com/srbs/cubescript-syntax-highlighting>


# An Overview of Cubescript

The iteration of Cubescript shipped with Lamiae included a bytecode compiler, which grants is a great many additional features and enhanced flexibility, as well as a significant bonus to speed.

Everything in CubeScript is accessible as a string, and conversion between forms is done implicitly without raising any errors. If for example you needed a number and you passed the string `"bob"`, you will get the number 0. The bytecode compiler optimises out superfluous conversions, if it's stored internally as an integer, it won't do any conversions if an integer is requested.

CubeScript draws heavy influences from LISP, and inherits many features, including one absolutely killer feature, the ability for code to generate code.

Just so we have a typical hello world sample...

	echo Hello World!

## Comments

The most important feature of any language is to know how to add empty statements that don't do anything.
With CubeScript that takes the form `//text here`, anything following two slashes is a comment and this makes the parser skip towards the next line, there is no means of continuing the line, such as C++ allows with `// text here \<newline>more text`

	//This is a comment
	//This is discarded and completely unused

## Aliases

Aliases are essentially user defined variables and macros. These store intermediaries. While all CubeScript idents have a stack, aliases are the only type whose stack is pushed and popped during use.

This may very well go over your head, but this is mentioned first up since it is a very important aspect of CubeScript and will likely be the basis of just about everything you do with it.

Aliases can be defined and set through several ways. **Firstly** there is the command `alias name [body]` which defines an alias named after the first param and gives it the value given by the second param.

	alias myalias 5

The **second** method is a unique feature, the one and only existing infix operator in CubeScript, all other commands and operators use prefix notation. This invocation is of the form `name = body` and for all intents and purposes, this is equivalent to `alias name [body]`.

	myalias = [echo "poodles"]

Aliases can also be defined through the `push` and `local` commands, but this is more a side effect of their behaviour, `local` will be discussed later in the Blocks section.

push is of the form `push id value [body]` and pushes a value onto the alias's stack, which is used during the execution of the body. It pops the stack immediately afterwards, returning it to its previous value.

	myalias = 5
	push myalias 10 [
		echo $myalias
	]
	echo $myalias

Anything except a number can be set to an alias, so you could set the most crazy things as an alias, you're not limited as long as it's not a number. And don't worry about the example, if it scares you, you will never encounter such code in the wild.

	[my
		alias
			] = [
				echo "stuff"
			]

This alias's name contains new lines and whitespace and is completely legal within cubescript, it will be read as `my^n^talias^n^t^t"`. See the Strings section for move information of what that means.

### Lookups

There are two ways to do look ups, the first is through the use of the `$` character, and the second through the use of the `@` character. The `@` character has rather complex and intricate rules, you may be better off familiarising yourself with the other aspects of CubeScript (Blocks especially) before trying to familiarise yourself with that.

The most basic and primitive form of the `$` based lookup is as described in the `push` example above. You simply prefix the name of an alias with the `$` character. You can also prefix it with multiple `$` characters to do recursive lookups.

	printvar = [
		echo The value of (escape $arg1) is: $$arg1
	]
	myalias = 10;
	printvar myalias

Also of special note here, when an alias is called as a user created command, the arguments it is called with are named `arg1`, `arg2`, `arg3`, etc, up to `arg24`. In the example above, printvar is called with the single parameter `myalias`, this is in turn aliased to `arg1`. We do a lookup of `$arg1` which returns the value `myalias` before passing it to the `escape` command, which will return `"myalias"`. We then print the value, the order is literally as follows `$$arg1` --> `$myalias` --> `10`

The name of the alias can also be generated via commands inside `()` blocks, or inside `[]` blocks through use of the `@` macro token. Let's say I want to loop through several named tokens with a predictable pattern, such as `arg1`, and company above. We can use some sort of iterator and generate the names on the fly. The smaller, and faster `@` version is shown further below. Also see Iterators below for a more thorough explanation of them.

	myalias = [
		loop i $numargs [
			echo $(concatword arg (+ $i 1))
		]
	]
	myalias 1 2 3 4

`numargs` is a reserved alias which documents the amount of arguments given to an invocation of an alias.

You can also specify string literals to lookup, for more information on the makeup of strings, consult Strings further below. This is written in the format, `$"myalias"` to lookup the alias, myalias. This has the unique feature of allowing double slashes, eg `$"//not a comment"` will literally lookup the alias "//not a comment".

**If you're new to CubeScript, the rest of this section will likely fly over your head.** It's advisable that you familiarise yourself with the other parts of CubeScript before venturing forth.

`@` is a macro token, and is one of CubeScript's many very Lispy features. It is very useful for generating code... from code. It works on the principles of substitution and nesting (see Blocks). `@` tokens can also be multiplied to raise the level of nesting at which substitution will take place, only `[]` blocks raise the nesting level. It is an error to have more `@` tokens than there are nesting levels.

`@` quite literally substitutes its contents into what you're calling, and with enough nesting of the tokens, you can even have the result be permanent

	myalias = 10
	foo = [
		echo @myalias
	]
	myalias = 5; foo

The above for example permanently substitutes 10 into foo, running foo will always echo 10 onto the screen, despite changing it to 5 immediately after. This is a very useful feature, as it allows you to add in persisting data where it might change, for example, the `sleep` command, the contents of its body argument are very much based on the state of the game upon its time of execution.

	//Every iteration here will print either 9 or 10, provided i hasn't changed in the interim.
	loop i 10 [
		sleep (* $i 100) [
			echo $i
		]
	]

	//This one will behave as expected, and print 0, 1, 2...
	loop i 10 [
		sleep (* $i 100) [
			echo @i
		]
	]

As a general rule, if you're scripting something with deferred execution that depends heavily in the context its run in, use `@` to substitute the values.

`@` can also be used for concatenation, the parser isn't too discriminatory with where you put them, as long as there is enough nesting for all the tokens. Take the above example using `$` to lookup the aliases, `arg1`, `arg2`, etc, in order. We can rewrite this in CubeScript by using blocks and the substitution powers of `@`. As a side effect, code is generally much shorter and somewhat faster through the use of `@` over calling `concatword`, whether one or the other is more readable is up to you.

	myalias = [
		loop i $numargs [
			// these two are equivalent.
			// echo $(concatword arg (+ $i 1))
			echo $[arg@(+ $i 1)]
		]
	]
	myalias 1 2 3 4

The macro token also has one final and very useful purpose, getting the whitespace in the code re-evaluated. Let's take the command, `getcampos` for example, it takes no no arguments and returns a list of 3 elements, such as `100 200 -300`, which is a lateral representation of the camera's coordinates at the time. If I want to call this against myalias as defined above, ie `myalias (getcampos)`, this would be passed in as a single argument, and in the case of the previous, print the result on only 1 line.

This is incidentally why macro use is often surrounded by a `[]` block, to avoid this effect and keep it as a singular unit. If I wanted to have the output of `getcampos` parsed as 3 discrete arguments, I can write my invocation of myalias, or another command like `at` (say, if I wanted to get the Y or Z coordinate), as follows.

	do [
		myalias @(getcampos)
	]

`do` is a command which executes what is given, verbatim. In this case it is used to give this snippet enough nesting to work.

## Commands/Operators

As previously mentioned, all commands and operators use prefix notation, with the exception of '=' in the context of `myalias = stuff`.


## Iteration

## Branching

### Lazy Evaluation
You can find more background about how this works in the Blocks section further below.

The short of it is, `()` blocks are executed on the spot, and the `&&` and `||` operators take a list of script blocks, which they execute in order from left to write. Let's take a look at the following piece of code, and see how it is evaluated.

	foo = 20
	bar = 50
	baz = 35
	if (&& (= $foo $bar) (< $foo $baz) (!= $bar $baz)) [
		echo pass!
	]

	// Because of how the () blocks work...
	// (&& (= $foo $bar) (< $foo $baz) (!= $bar $baz))
	// will be interpreted as...
	// (&& 0 1 1)


Essentially, when using `()` blocks for your comparisons, each and every comparison will always be done with the results substituted in. So if you had comparisons you only want done under certain conditions, you could put them inside a `[]` block, like so.

	foo = 20
	bar = 50
	baz = 35
	if (&& [= $foo $bar] [< $foo $baz] [!= $bar $baz]) [
		echo pass!
	]

Because of how the `[]` blocks work, that will literally be executed as is. With the above example, it will see that `[= $foo $bar]` is false, aka 0, and terminate there without evaluating the other two conditions.


Now, if you wanted to turn lazy evaluation up to 11, you can use another esoteric feature available in CubeScript. The last statement of a block is responsible for the return value. Take our example for instance, `baz` isn't needed until the second comparison is done, so we can defer its creation/initialisation until then.

To do this, we'd write it as follows, with the initialisation of the variable inside the block. We can put either the comparison last, or use the `result` command to explicitly set the result. We will do the former for simplicity's sake.

	foo = 20
	bar = 50
	if (&& [= $foo $bar] [baz = 35; < $foo $baz] [!= $bar $baz]) [
		echo pass!
	]

## Strings

Strings are basically just a collection of characters, and always surrounded by `""` characters when whitespace is involved. Strings are a special context as it literally reads text verbatim until the terminating `"` character. A newline also terminates the string context. Unlike Bash and other shell languages, which can have substitutions in string literals, CubeScript does not support such a feature, strings are WYSIWYG, with the exception of escaped characters...

To add an escaped character, you enter `^` and then enter the character you want escaped. It will then add the next character, even a linefeed (\n), onto the end of the string as is. There are a few special cases and they are summarised in the list below.

	// ^<newline> allows the sentence to stretch over multiple lines
	string1 = "this is a string^
	over multiple lines"

	// ^t inserts a tabulator character
	string2 = "My^tstring"

	// ^n inserts a linefeed character, aka a newline.
	string3 = "My string^nuses^n3 lines."

	// ^" allows you to insert a literal " character into the string
	string4 = "This is my ^"string^""

	// ^^ inserts a ^ character into the string
	string5 = "This string contains the character, ^^."

	// ^f# inserts a format token
	string6 = "^f0This string is coloured green"


There are various tokens that can be given to `^f#`, the most common ranges from 0-7, or uses the letter, `r`, or `s`. They're listed as follows, also note that Lamiae supports 24 additional colours. These can be accessed by a capital letter, such as 'A' or 'G', the ones listed here are supported by all cube 2 derivatives.

* `s` pushes the current colour onto the colour stack
* `r` pops the colour stack, restoring the previous colour
* `0` Colours the coming text green
* `1` Colours the coming text blue
* `2` Colours the coming text yellow
* `3` Colours the coming text red
* `4` Colours the coming text grey
* `5` Colours the coming text magenta
* `6` Colours the coming text orange
* `7` Colours the coming text white

Anything else will restore the default colour.

## Blocks

## List management

# Reading command prototypes
As the documentation is woefully incomplete, you may be required to consult the actual source code from time to time. This little section is here to help you read and understand the command prototypes scattered throughout the code.