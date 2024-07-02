In computer programming, a macro is a rule or pattern that specifies how a certain input should be mapped to a replacement output. In our case, a macro can replace anything, from a sequence of command to a single tile. Well used, they can make writting rules much more easier, clearer and faster. A macro can have parameters that are replaced by their values when the macro is called.

## Definition

> [!WARNING]
> Macros are optional, but if you choose to use them, you must define them **at the beginning** of your Powerrules file. They also must be before all your rules, and before your [default tile](Default_tile) if you specified one. As soon as the parser finds no more macro definitions, it will start to parse the rules and no more macro definitions will be parsed.

> [!NOTE]
> Note that you cannot use [comments](Comment) ([command](Commands)) between your macros, because the parser will consider them as the end of the macro definitions.

A macro can be defined using the keyword `def`. You must assign it a name that may include letters, underscores (`_`) and numbers, but should not contain spaces.

To define its content, use the equal sign `=`, (optionally followed by a line break), and enclose it within double quotes (`"`). The content is the string that will replace the call of the macro.

```
def name = "content"
```

For instance, the code above creates a new macro called `name` that will replace its call with the string `content`. If you want your macro to have parameters, you can add them in parentheses after the name of the macro and use them in the content of the macro using the `<` and `>` symbols:

```
def add_2_comments(line 1, line 2) =
"# <line 1>
# <line 2>"
```

The code above creates a new macro called `add_2_comments`. When called, this macro will replace its call with the 2 lines of comments as shown in the definition. `<line 1>` and `<line 2>` will be replaced with the given values.

> [!NOTE]
> Using empty parentheses creates a parameter named with an empty string. So these are not the same:
> - `def a = "..."` -> 0 parameter
> - `def a() = "..."` -> 1 parameter
> 
> In the latter case, the parameter can be used in the macro content with `<>`.

> [!NOTE]
> Parameters are seperated only by commas `,` therefore the names of the parameters cannot contain commas

> [!NOTE]
> Parameters names are trimmed: the leading and trailing spaces are removed. For instance `def a(p1, p2) = ...` will create a new macro with 2 parameters named `p1` and `p2` (excluding the space) and not <code>&nbsp;p2</code>.

> [!WARNING]
> Your macros have to be defined in order. Calling another macro defined later in the content of a macro, will not work.

## Call

To invoke a macro, use a dollar sign (`$`) followed by the name of the macro: `$name`. If the macro has parameters, you must give the right number of it between parentheses right after the macro's name.

For instance:

```
$add_2_comments(this is a comment,and this is another one)
```

will be replaced by the content of the `add_2_comments` macro as follows:

```
# this is a comment
# and this is another one
```

> [!WARNING]
> The parameters' names are trimmed but their values are not. That's why there is no space character between `,` and `and this is...` in the example above.

## Usage in the language

You can use macros to avoid writing the same thing multiple times. For example, at the beginning of each rule, all full tiles are often replaced by a default tile. In this case you can write:

```
def reset(tile) =
"replace
    with <tile>
    if 0 0 is full"
```

Then you can use it at the beginning of your rules:

```
[My first rule]

$reset(1)
...

[My second Rule]

$reset(6)
...
```
