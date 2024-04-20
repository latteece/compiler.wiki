Commands are at the centre of this project. They allow you to create DDNet rules that can be used in the map editor.

## General syntax

Commands are structured in statements that contain the parameters of the commands. They must all be in one of the following forms:

```
<command> <statement name> <param>
```

*The above syntax is not recommended for more than very short commands such as `replace with 1+0`.*

```
<command>
  <statement name> <param>
```

```
<command>
  <statement name>
    <param>
```

As shown above, the indentation is necessary and consists of **two spaces**.

## Statements

Here is a description of the various statements. To see what they "mean", refer to the specific command page:

| Command | With statement | If statement | Random statement | Rotate statement | Type statement |
|:-|:-:|:-:|:-:|:-:|:-:|
| [`replace`](https://github.com/lomination/ddnettools/wiki/Replace) | <span style="color:green">Yes</span> | <span style="color:yellow">Opt</span> | <span style="color:yellow">Opt</span> | <span style="color:yellow">Opt</span> | <span style="color:red">No</span> |
| [`shadow`](https://github.com/lomination/ddnettools/wiki/Shadow) | <span style="color:green">Yes</span> | <span style="color:yellow">Opt</span> | <span style="color:red">No</span> | <span style="color:red">No</span> | <span style="color:yellow">Opt</span> |

### With statement

The with statement is used to specify one or more tiles. It follows the syntax above, where `<param>` must be one or more [tiles](https://github.com/lomination/ddnettools/wiki/Tile) separated by whitespace. For example (in general case):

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

```
<command>
  with
    <tile>
    <tile>
    <tile>
```

### If statement

The if statement is used to specify the conditions that must be met for the command to be executed. It also follows the general syntax where `<param>` is one or more [conditions](https://github.com/lomination/ddnettools/wiki/Condition). For example:

```
<command>
  if <condition>
```

```
<command>
  if
    <condition>
```

You can use multiple conditions by separating them with an ampersand `&` and possibly spaces:

```
<command>
  if <condition> &
    <condition> &
    <condition>
```

```
<command>
  if
    <condition> &
    <condition> &
    <condition>
```
