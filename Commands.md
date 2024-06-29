Commands are at the center of the Powerrules language. They allow you to create DDNet rules that can be used in the DDNet client's map editor.

## General syntax

Commands are structured in statements that contain parameters. They must be in one of the following forms:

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

As shown above, the indentation is necessary and consists of four spaces (or a tab character but not recommended).

Commands are most of the time used with multiple statements. The syntax is the same in the latter case. For instance:

```
<command>
    <statement name> <param>
    <statement name>
        <param>
```

Note that the order of the statement is not important and does not change the behaviour of the command.

## Statements

For a certain command, some statements are required, some are optional and some must not be used in it, as shown in the following table:

| Command            |       [With](#with-statement)        |      [Apply](#apply-statement)       |         [On](#on-statement)          |      [Using](#using-statement)       |    [Neutral](#neutral-statement)     |          [If](#if-statement)          |      [Random](#random-statement)      |      [Rotate](#rotate-statement)      |        [Mode](#mode-statement)        |
| :----------------- | :----------------------------------: | :----------------------------------: | :----------------------------------: | :----------------------------------: | :----------------------------------: | :-----------------------------------: | :-----------------------------------: | :-----------------------------------: | :-----------------------------------: |
| [Replace](Replace) | &#128994; <span style="color:green">Yes</span> |  &#10060; <span style="color:red">No</span>   |  &#10060; <span style="color:red">No</span>   |  &#10060; <span style="color:red">No</span>   |  &#10060; <span style="color:red">No</span>   | &#129000; <span style="color:yellow">Opt</span> | &#129000; <span style="color:yellow">Opt</span> | &#129000; <span style="color:yellow">Opt</span> |   &#10060; <span style="color:red">No</span>   |
| [Shadow](Shadow)   | &#128994; <span style="color:green">Yes</span> |  &#10060; <span style="color:red">No</span>   |  &#10060; <span style="color:red">No</span>   |  &#10060; <span style="color:red">No</span>   |  &#10060; <span style="color:red">No</span>   | &#129000; <span style="color:yellow">Opt</span> |   &#10060; <span style="color:red">No</span>   |   &#10060; <span style="color:red">No</span>   | &#129000; <span style="color:yellow">Opt</span> |
| [Shape](Shape)     |  &#10060; <span style="color:red">No</span>   | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> |   &#10060; <span style="color:red">No</span>   | &#128994; <span style="color:green">Yes</span>  | &#129000; <span style="color:yellow">Opt</span> |   &#10060; <span style="color:red">No</span>   |

Note that the [comment](Comment) is not in the above table because although it is considered as a command, it is not structured in statements as others. Check out the [comment page](Comment) for more information about it.

### With statement

The `with` statement is used to specify one or more [tiles](Tile) placed by a command. It is required in the [replace](Replace) and [shadow](Shadow) commands. When multiple tiles are specified, they must be separated by at least one space, as follows:

```
<command>
    ...
    with <tile>
```

```
<command>
    ...
    with <tile> <tile> <tile>
```

```
<command>
    ...
    with
        <tile> <tile>
```

### Apply statement

The `apply` statement is used to specify a pattern to be applied in the [shape command](Shape). The parameter of this statement is a [pattern](Pattern), i.e. a grid of **non-whitespace characters** that can be seen as a sequence of lines seperated with newline, and where lines are sequences of characters eventually seperated by spaces.

For instance:

```
<command>
    ...
    apply
        <char> <char> <char>
        <char> <char> <char>
```

### On statement

The `on` statement works the same way as the [`apply` statement](#apply-statement). As the `apply` statement, it is used in the [shape command](Shape) but for a different purpose. It allows you to specify the pattern that the layer must match for a [shape command](Shape) to be executed. The parameter of this statement is also a [pattern](Pattern).

For instance:

```
<command>
    ...
    on
        <char> <char> <char>
        <char> <char> <char>
```

### Using statement

The `using` statement allows you to specify to what correspond the characters in a [pattern](Pattern) (used in [`apply`](#apply-statement) and [`on`](#on-statement) statements). It takes as parameter a [dictionary](Dictionary) that associates a [tile](Tile) or a [matcher](Condition#matcher) to each used character.

It must follow the following syntax:

```
<command>
    ...
    using
        <char> -> <tile or tile matcher>
        <char> -> <tile or tile matcher>
        ...
```

### Neutral statement

The `neutral` statement is a required statement of the [shape command](Shape). It determines the [tile](Tile) that will be used to clean the overlaps of the placed shapes: two shapes can sometimes overlap each other, so one will be earased with this tile.

It follows this simple syntax:

```
<command>
    ...
    neutral <tile>
```

### If statement

The `if` statement is used to specify the conditions that must be met for the command to be executed. It is also called `when` statement. It takes as parameter one or more [conditions](Condition#matcher) seperated by an ampersand `&` and a newline. It is optional in the [replace](Replace) and [shadow](Shadow) commands.

Here are some examples of its syntax:

```
<command>
    ...
    if <condition>
```

```
<command>
    ...
    when
        <condition> &
        <condition>
```

### Random statement

The `random` statement allow you to specify the chance that the command has, to be executed. It can be specified either as a probability between 0 and 1, or as a percentage followed by a percent character `%`. For example, these are equivalent:

```
<command>
    ...
    random 50%
```

```
<command>
    ...
    random 0.5
```

### Rotate statement

The `rotate` statement is a shortcut that allows you to execute the same command (available for the [replace](Replace) and [shape](Shape) commands) in different [directions](Tile#direction). This statement takes as parameter at least one direction but mostly two or more directions.

Note that there is no default value, i. e. using `+1` as parameter of this statement will only execute the command in the `+1` rotation and not also in the default rotation `+0`. So, using `+0` as parameter of this statement, and not using the statement in a command give the same result.

The rotations can be seperated by spaces but it is optional:

```
<command>
    ...
    rotate <direction><direction><direction>
```

```
<command>
    ...
    rotate
        <direction> <direction> <direction>
```

### Mode statement

The `mode` statement is used to specify the [mode](Mode) of a [shadow](Shadow) command. It determines whether smoother external corners should be placed (`soft`) or not (`normal`).

```
<command>
    ...
    mode soft
```

```
<command>
    ...
    mode normal
```
