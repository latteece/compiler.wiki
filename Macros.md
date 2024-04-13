You can use macros to write faster and to avoid writing a command a lot of times. A macro can have parameters that will be replaced by their values when the macro is called.

## Definition

You can define macro with the following syntax:
```def myMacro = "# add a little comment"```
This code will create a new macro called `myMacro` and that will replace its call by the string `# add a little comment`. If you want your macro to have parameters, you can add them between brackets:
```def anotherMacro(reason) =
"# add a little comment because <reason>"```
This one will replace its call by the string `# add a little comment because <reason>` in which `<reason>` will be replaced by the given value in parameter.


## Call and use

To call a macro, you need to 
```$myMacro```