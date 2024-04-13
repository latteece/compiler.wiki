You can use macros to write faster and to avoid writing a command a lot of times. A macro can have parameters that will be replaced by their values when the macro is called.

## Definition

You can define macro with the following syntax:
```def myMacro = "# add a little comment"```
This code will create a new macro called `myMacro` and that will replace its call by the string `# add a little comment`. If you want your macro to have parameters, you can add them between brackets:
```def anotherMacro(thing,reason) =
"# add a little <thing> because <reason>"```
This one will replace its call by the string `# add a little <thing> because <reason>` in which `<reason>` will be replaced by the given values in the parameters.

Note that using empty brackets create a parameter named with an empty string. So `def a = "..."` is not equal to `def a() = "..."`. In the latter case, the parameter can be used with `<>` (`def b() = "hey <>"` is exactly the same than `def b(param) = "hey <param>"`).

## Call and use

To call a macro, you need to use a `$` followed by the name of the macro:
```$myMacro```
This will be replaced by (according to the definition above):
```# add a little comment```
It works the same way with a macro with parameters:
```anotherMacro(comment,that's the way it is)```
This will return:
```# add a little comment because that's the way it is```

Note that parameters are separated __only__
***
