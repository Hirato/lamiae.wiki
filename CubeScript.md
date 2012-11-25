Lamiae inherits the scripting language as defined in cube 2, known as CubeScript. There are two very important things to note before getting started.

**Firstly**, Cubescript is incompatible with static word wrapping, a newline, as well as a `;` character denotes the end of a statement.

**Secondly**, your editor should be configured to open blocks via the characters, `[]()` on the **same** line. New lines are bad as they will terminate the statement and parse the contents of the brackets as a separate statement.

Whilst indenting doesn't matter to the parser, we would strongly advise using tabulators set to jumps of 4 spaces or higher.

# Syntax Highlighting
A syntax highlighter is a really useful tool when writing code, and there are a few publically available for CubeScript.

1. Kate from KDE 4.10.x or newer.
	users of 4.9.3 or earlier can navigate to `Settings --> Configure Kate --> Open/Save --> Modes/Filetypes --> Download Highlight Files` to get updated highlighter files, including one for CubeScript
2. **TextMate, NotePad++, and SublimeText** users can get one from <https://github.com/srbs/cubescript-syntax-highlighting>


# An Overview of Cubescript

The iteration of Cubescript shipped with Lamiae included a bytecode compiler, which grants is a great many additional features and enhanced flexibility, as well as a significant bonus to speed.

Everything in CubeScript is accessible as a string, and conversion between forms is done implicitly without raising any errors. If for example you needed a number and you passed the string `"bob"`, you will get the number 0. The bytecode compiler optimises out superfluous conversions.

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

This may very well go over your head, but this is mentioned first up since it is a very important aspect of cubescript and will likely be the basis of just about everything you do with it.

Aliases can be defined and set through several ways. **Firstly** there is the command `alias alias [body]` which defines an alias named after the first param and gives it the value given by the second param.

	alias myalias 5

The **second** method is a unique feature, the one and only existing infix operator in CubeScript, all other commands and operators use prefix notation. This invocation is of the form `alias = body` and for all intents and purposes, this is equivalent to `alias alias [body]`.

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

This alias's name contains new lines and whitespace and is completely legal within cubescript

## Commands/Operators

As previously mentioned, all commands and operators use prefix notation, with the exception of '=' in the context of `myalias = stuff`.

## Branching

## Iteration

## Strings

## Blocks

## List management

# Reading command prototypes
As the documentation is woefully incomplete, you may be required to consult the actual source code from time to time. This little section is here to help you read and understand the command prototypes scattered throughout the code.