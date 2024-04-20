You can use macros to speed up writing by avoiding writing the same command multiple times. A macro can have parameters that are replaced by their values when the macro is called.

## Definition

Macros must be defined at the beginning of the file. As soon as the parser finds no more macro definitions, it will kill itself and no more definitions will be parsed. Note that you cannot use comments between your macros, because the parser will consider them as the end of the macro definitions.

You can define macros using the following syntax:

```
def name = "content"
```

This code creates a new macro called `name` and replaces its call with the string `content`. If you want your macro to have parameters, you can add them in parentheses after the name of the macro and use them in the content of the macro using the `<` and `>` symbols:

```
def addComments(line 1,line 2) =
"# <line 1>
# <line 2>"
```

The code above creates a new macro called `addComments`. When called, this macro will replace its call with the 2 lines of comments as shown in the definition. `<line 1>` and `<line 2>` will be replaced with the given values.

**Note** that:
- using empty parentheses creates a parameter named with an empty string. So `def a = "..."` (-> 0 parameter) is not the same as `def a() = "..."` (-> 1 parameter). In the latter case, the parameter can be used in the macro content with `<>`.
- parameters are seperated only by commas `,` therefore the names of the parameters cannot contain commas
- `def a(p1, p2) = ...` will create a new macro with 2 parameters named `p1` and `p2` (excluding the space)
- macros have to be defined in order. Calling another macro defined later in the content of a macro, will not work.

## Call

To invoke a macro, type a dollar sign (`$`) followed by the name of the macro.

```
$myMacro
```

This will be replaced by the content of the `myMacro` macro. It works the same way with parameters:

```
$addComments(this is a comment,and this is another one)
```

According to the definition above, this will result in:

```
# this is a comment
# and this is another one
```

## Usage in the language

You can use macros to avoid writing the same thing multiple times. For example, at the beginning of each rule, all full tiles are often replaced by a default tile. In this case you can write:

```
def reset(tile) =
"replace
  with <tile>
  if 0 0 is full"

[rule 1+0]

$reset(1)
...

[rule 2]

$reset(1+2)
...
```
