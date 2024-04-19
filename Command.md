Commands are the center of this project. They allow you to generate DDNet rules that can be used in the map editor.

## General syntax

Commands are structured in statements that contain the parameters of the commands. All of them must be under one of the following forms:
```
<command> <statement name> <param>
```
The syntax above is not recommended for more than very short command such as `replace with 1+0`.
```
<command>
  <statement name> <param>
```
```
<command>
  <statement name>
    <param>
```

As shown above, the indentation is necessary and consists in **two** space characters.

## Statements

Here is a description of the different statements. To see what they "mean", refer to the specific command page:

| Command | With statement | If statement | Random statement | Rotate statement | Type statement |
|:--------|:--------------:|:------------:|:----------------:|:----------------:|:--------------:|
| [`replace`](https://github.com/lomination/ddnettools/wiki/Replace) | <span style="color:green">Yes</span> | <span style="color:yellow">Opt</span> | <span style="color:yellow">Opt</span> | <span style="color:yellow">Opt</span> | <span style="color:red">No</span> |
| [`shadow`](https://github.com/lomination/ddnettools/wiki/Replace) | <span style="color:green">Yes</span> | <span style="color:yellow">Opt</span> | <span style="color:red">No</span> | <span style="color:red">No</span> | <span style="color:yellow">Opt</span> |

### With statement

The with statement is used to specify one or more tile. It follows the syntax above, where `<param>` has to be one or more [tiles](https://github.com/lomination/ddnettools/wiki/Tile) seperated by white spaces. For example (in general case):
```
<command>
  with <tile>
```
```
<command>
  with
    <tile>
```
```
<command>
  with <tile>
    <tile>
    <tile>
```

### If statement

The if statement is used to specify the conditions to be met for the command to be executed. It also follows the general syntax where `<param>` is one or more [conditions](https://github.com/lomination/ddnettools/wiki/Condition). For example:
```
<command>
  if <condition>
```
```
<command>
  if
    <condition>
    <condition>
```
