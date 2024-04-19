You can use macros to write faster by avoiding writing the same command multiple times. A macro can have parameters that will be replaced by their values when the macro is called.

## Definition

Macros have to be defines at the beggining of the file. Once the parser does not find a new macro definition anymore, it kills itself and no more definition will be executed. Note that you cannot use comments between your macros because the parser will consider them as the end of the macro definitions.

You can define macro with the following syntax:
```
def name = "content"
```
This code will create a new macro called `name` and that will replace its call by the string `content`. If you want your macro to have parameters, you can add them between parentheses after the name of the macro and use them in the content of the macro using `<` and `>` symbols:
```
def addComments(line 1,line 2) =
"# <line 1>
# <line 2>"
```
The code above will create a new macro named `addComments`. When called, this macro will replace its call by the 2 line of comment  as shown in the definition. `<line 1>` and `<line 2>` will be replaced by the given values.

**Note** that:
- using empty parentheses create a parameter named with an empty string. So `def a = "..."` (-> 0 parameters) is not the same as `def a() = "..."` (-> 1 parameter). In the latter case, the parameter can be used in the macro content with `<>`.
- parameters are seperated only by commas `,` therefore the names of the parameters cannot contain commas
- `def a(p1, p2) = ...` will create a new macro with 2 parameters named `p1` and <code>&nbsp;p2</code> (including the space character!). Trying to access the second parameter using `<p2>` may generate an error or give an unexpected result.
- macros have to be defined in order. Calling in the content of a macro, another macro defined later will not work.

## Call

To call a macro, you need to write a `$` followed by the name of the macro.
```
$myMacro
```
This will be replaced by the content of the macro `myMacro`. It works the same with parameters:
```
$addComments(this is a comment,and this is another one)
```
According to the definition above, this will result in:
```
# this is a comment
# and this is another one
```

## Use in the language

You can use macros to avoid writing the same thing multiple times. For example, at the beggining of each rule, all full tiles are often replaced by a default one. In this case you can write:
```
def reset(tile) =
"replace
  with <tile>
  if 0 0 is full"

[rule 1]

$reset(1)
...

[rule 2]

$reset(2)
...
```
