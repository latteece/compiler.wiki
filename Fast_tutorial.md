- [Intro](#intro)
- [Structure](#structure)
- [General](#general)
- [Comment](#comment)
- [Tiles](#tiles)
- [Macros](#macros)
- [Outro](#outro)

### Intro

This tutorial is made for those experienced with the DDNet rules language. It will focus on the differences with the Powerrules language. You can find other tutorials [here](Tutorial).

Powerrules has a similar structure to DDNet rules, i.e. both are structures in [rules](Rule) which have a name given between brackets as in DDNet rules language. The main difference is located in the content of rules.

### Structure

A Powerrules file is structured as follows and this order cannot be changed:

1. Define some [Macros](Macro) (optional)
2. Set a [temporary tile](Temporary_tile) (optional)
3. Define your [rules](Rule)

Macros are mentioned [later in the page](#macros). 

You can have a look at the [temporary tile page](Temporary_tile) but it is not important to understand how to use Powerrules.

### General

Rules contain [commands](Commands). There are 4 commands: [replace](Replace), [shadow](Shadow), [shape](Shape), and [comment](Comment) to which we will return later. These commands take parameters as [statements](Commands#statements) and follow this synthaxe:

```
<command>
    <statement>
        <parameter>
```

```
<command>
    <statement>
        <parameter>
    <statement>
        <parameter>
```

```
<command>
    <statement>
        <parameter>
    <statement>
        <parameter>
    <statement>
        <parameter>
```

And so on, with more statements...

As you can see, the **indentation is important**. One indent consists of 4 spaces. A tab character can also be used by it is not recommended.

In the example above, `<command>` designate a command keyword (`replace`, `shadow` or `shape`) and `<statement>` designates a [statement keyword](Commands#statements) (`with`, `apply`, `random`, ...). The Powerrules **language is case sensitive** so these keywords should be in lower case. The same applies to the other keywords (such as [`is`](Operator), [`there`](Condition#current-position), ...) in the language that always are in lower case.

### Comment

As mentioned earlier, the [comment](Comment) is a command. This means that comments (that begin with `# ...` as in DDNet rules language) are written in the output files.

However, there is another comment which is not a command because it is not written in the output file. This one is written with double slash `//` (creates a single line comment) or betweetn `/*` and `*/` (creates a multi line comment). It can be used to give informations or details about what you do in Powerrules. See [the comment page](Comment#warning) to learn more about the **two types of comment**.

### Tiles

In Powerrules, [tiles](Tile) need to be given as in DDNet rules in the `Index` statement or after the `INDEX` or `NOTINDEX` keyword. Tiles consist of an [index](Tile#index) and a [direction](Tile#direction).

The [index](Tile#index) works the same as in DDNet rules but it is written **using [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal)**, so it can be seen as the position of the tile in the tile layer under the form `<row><column>`.

The [direction](Tile#direction) is completely different from DDNet rules' one. It consists of a sign `+` or `-` followed by a digit between 0 and 3. We can take the following image as the diagram of a tile. By default, the arrow goes from the top-left corner to the top-right corner.

[![](imgs/p0.svg)](imgs/p0.svg)

First, The sign defines whether the tile is flipped horizontally (by axial symmetry along the y-axis) or not:

|      Plus `+`: not flipped      |       Minus `-`: flipped        |
| :-----------------------------: | :-----------------------------: |
| [![](imgs/p0.svg)](imgs/p0.svg) | [![](imgs/m0.svg)](imgs/m0.svg) |

Then the digit correspond to the number of 90-degrees rotations, either clockwise if the sign is `+` or reverse clockwise if the sign is `-`. So:

| Direction | Corresponding transformations                    | Equivalent in DDNet rules |             Diagram             |
| :-------: | :----------------------------------------------- | :------------------------ | :-----------------------------: |
|   `+0`    | None                                             | `NONE`                    | [![](imgs/p0.svg)](imgs/p0.svg) |
|   `+1`    | Clockwise rotation                               | `ROTATE`                  | [![](imgs/p1.svg)](imgs/p1.svg) |
|   `+2`    | Clockwise rotation twice                         | `XFLIP YFLIP`             | [![](imgs/p2.svg)](imgs/p2.svg) |
|   `+3`    | Clockwise rotation three times                   | `XFLIP YFLIP ROTATE`      | [![](imgs/p3.svg)](imgs/p3.svg) |
|   `-0`    | Horizontal flip                                  | `XFLIP`                   | [![](imgs/m0.svg)](imgs/m0.svg) |
|   `-1`    | Horizontal flip and anticlockwise rotation       | `YFLIP ROTATE`            | [![](imgs/m1.svg)](imgs/m1.svg) |
|   `-2`    | Horizontal flip and anticlockwise rotation twice | `YFLIP`                   | [![](imgs/m2.svg)](imgs/m2.svg) |
|   `-3`    | Horizontal flip and anticlockwise rotation twice | `XFLIP ROTATE`            | [![](imgs/m3.svg)](imgs/m3.svg) |

### Macros

The Powerrules language introduces [macros](Macro) that can be used to write multiple times similar Powerrules codes. You can have a look at the [macro page](Macro) to learn more about how to use them. Note that, as mentioned in the [structure](#structure), you must define your macros before your rules.

### Outro

Now you should know everything important to learn Powerrules from DDNet rules. I recommend you to check the commands pages to learn more about their usage.
