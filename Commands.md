Commands are at the center of the Powerrules. They allow you to create DDNet rules that can be used in the map editor.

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

When a statement takes as parameter a sequence of things, you can add a newline after the sequence's seperator that can be spaces or a given character. For instance with conditions in an [`if`](#if-statement):

```
<command>
  ...
  if <condition> &
    <condition>
```

## Statements

For a certain command, some statements are required, some are optional and some must not be used in it, as shown in the following table:

| Command            |       [With](#with-statement)        |      [Apply](#apply-statement)       |         [On](#on-statement)          |      [Using](#using-statement)       |    [Neutral](#neutral-statement)     |          [If](#if-statement)          |      [Random](#random-statement)      |      [Rotate](#rotate-statement)      |        [Type](#type-statement)        |
| :----------------- | :----------------------------------: | :----------------------------------: | :----------------------------------: | :----------------------------------: | :----------------------------------: | :-----------------------------------: | :-----------------------------------: | :-----------------------------------: | :-----------------------------------: |
| [Replace](Replace) | <span style="color:green">Yes</span> |  <span style="color:red">No</span>   |  <span style="color:red">No</span>   |  <span style="color:red">No</span>   |  <span style="color:red">No</span>   | <span style="color:yellow">Opt</span> | <span style="color:yellow">Opt</span> | <span style="color:yellow">Opt</span> |   <span style="color:red">No</span>   |
| [Shadow](Shadow)   | <span style="color:green">Yes</span> |  <span style="color:red">No</span>   |  <span style="color:red">No</span>   |  <span style="color:red">No</span>   |  <span style="color:red">No</span>   | <span style="color:yellow">Opt</span> |   <span style="color:red">No</span>   |   <span style="color:red">No</span>   | <span style="color:yellow">Opt</span> |
| [Shape](Shape)     |  <span style="color:red">No</span>   | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> |   <span style="color:red">No</span>   | <span style="color:green">Yes</span>  | <span style="color:yellow">Opt</span> |   <span style="color:red">No</span>   |

Note that the [comment](Comment) is not in the above table because although it is considered as a command, it is not structured in statements as others. Check out the [comment page](Comment) for more information about it.

All required statemtens must be placed before all optional ones. However, there is no order neither between required statements nor between optional statements.

### With statement

The `with` statement is used to specify one or more [tiles](Tile). It is required in the [replace](Replace) and [shadow](Shadow) commands. When multiple tiles are specified, they must be separated by at least one space.

### Apply statement

The `apply` statement is used to specify a pattern to be applied in the [shape command](Shape). The parameter of this statement is a [pattern](Pattern), i.e. a grid of characters that can be seen as a sequence of lines seperated with, and where lines are sequences of characters eventually seperated by spaces.

### On statement

The `on` statement works the same way as the `apply` statement. It is also used in the [shape command](Shape) but for a different purpose. It allows you to specify the pattern that the layer must match for a [shape command](Shape) to be executed. The parameter of this statement is a [pattern](Pattern), i.e. a grid of characters that can be seen as a sequence of lines seperated with, and where lines are sequences of characters eventually seperated by spaces.

### Using statement

The `using` statement allows you to specify to what correspond the characters in a [pattern](Pattern) (used in `apply` and `on` statements). It takes as parameter a [dictionary](Dictionary) that associates a [tile](Tile) or a [matcher](Condition#matcher) to each used character.

### Neutral statement

The `neutral` statement is a required statement of the [shape command](Shape). It determines the [tile](Tile) that will be used to clean the overlaps of the shapes. Two shapes can sometimes overlap each other, so one will be earased with this tile.

### If statement

The `if` (or `when`) statement is used to specify the conditions that must be met for the command to be executed. It takes as parameter one or more [conditions](Condition#matcher) seperated by an ampersand `&`. It is also possible to add a newline after the ampersand.

### Random statement

The `random` statement allow you to specify the chance that the command has, to be executed. It can be specified with as a probability between 0 and 1 or as a percentage preceded by a percent character `%`.

### Rotate statement

The `rotate` statement is a shortcut that allows you to execute the same command in different [directions](Tile#direction). This statement takes as parameter at least one direction but mostly two or more directions.

### Type statement

The `type` statement is used to specify the [type](Type) of a shadow command. It allows you to make different shapes such as grass-like or freeze-like ones. Grass-like shapes often use `-e+i` (no external corners but internal ones) whereas freeze-like shapes often use `+e-i` (no internal corners but external ones).
