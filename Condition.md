A condition consists of a [position](#position), a [test operator](#operator) and a [matcher](#matcher). It can be used in an `if` statement to make a command to be executed at particular position only if the specified tiles are present around it.

It must follow one of the following syntaxes:

```
<command>
    ... 
    if <pos> <op> <matcher>
```

```
<command>
    ...
    if
        <pos> <op> <matcher>
```

You can use multiple conditions by separating them with an ampersand character `&`. For instance:

```
<command>
    ...
    if <pos> <op> <matcher> &
        <pos> <op> <matcher>
```

```
<command>
    ...
    if
        <pos> <op> <matcher> &
        <pos> <op> <matcher>
```

## Position

The position is actually a relative position. The command will be executed on each tile in the grid of the tile layer from where the given position met the operator and the matcher. There are two ways to write a position.

### Coordinates

The first one is similar to the DDNet rules method to write positions, i. e. by give the coordinates of it. It consists of two digits. The first digit corresponds to the x-axis from left to right (`1` denotes the tile on the right) and the second digit corresponds to the y-axis **from top to bottom** (`1` denotes the tile below).

> [!NOTE]
> It must match the regex `-?\d+ +-?\d+` (Java): possibly a minus sign `-` followed by one or more digits from `0` to `9`, repeated twice and separated by one or more spaces.

### Cardinal points

The second way is by giving a sequence of cardinal points to go from the original tile to the aimed tile. The cardinal points are north `n`, south `s`, east `e` and west `w`.

> [!NOTE]
> It must match the regex `[nsew]+` (Java): either a sequence of letters among `n`, `s`, `e` and `w`.

The position zero (x=0, y=0) can be given by writing either `o` or `there`.

> [!WARNING]
> Two opposite cardinal points (north and south, or east and west), cannot be given in the same position. They would cancel each other out and moreover, they would make the code less clear.

> [!NOTE]
> There is multiple ways using this method to write the same position (for example `ne` and `en` are the same: `1 -1`).

### Examples

The red square in the center of the following diagram is considered the original position (x=0, y=0).

[![pos.svg](imgs/pos.svg)](imgs/pos.svg)

Here are some examples of the usage of both methods.

| Square         |            Position            |
| :------------- | :----------------------------: |
| Red            |    `0 0` or `o` or `there`     |
| Green          | `2 -2` or `nnee` or `nene` ... |
| Blue           |  `-2 1` or `sww` or `wws` ...  |
| Purple         |    `-1 -1` or `nw` or `wn`     |
| Hatched red    |  `1 2` or `sse` or `ess` ...   |
| Hatched green  |         `0 -1` or `n`          |
| Hatched blue   |          `0 1` or `s`          |
| Hatched purple |         `2 0` or `ee`          |

*"..." -> not exhaustive.*

## Operator

The operator determines whether the tile at the given position must match the condition or not for the command to be executed.

If the operator is positive (`is`), the command is executed only if the tile at the given position matches the matcher. Otherwise, if the operator is negative (`isnot`), the tile at the given position must not match the matcher for the command to be executed.

> [!NOTE]
> The operator must match the regex `is|isnot` (Java): either the word `is` or the word `isnot`. It is case-sensitive.*

## Matcher

The matcher is the value that the tile at the given position must match (or not, depending on the operator) for the command to be executed.

There are 3 types of matchers: the [full (or empty) matcher](#full-and-empty-matchers), the [edge matcher](#edge-matcher) and the [generic matcher](#generic-matcher).

### Full and empty matchers

The full and empty matchers work in the same way so they can be grouped together.
- the full matcher returns a true value when the tile at the specified position is full, i.e. the index of the tile must be different from `0`. This matcher is written as `full` (case-sensitive)
- the empty matcher is the opposite. It returns true when the page is empty at the given position, i.e. its index is equal to `0`. This matcher is written `empty`  (case-sensitive)

For example, to ensure that the current position is full you can use one of the following methods:
- `if 0 0 is full`
- `if 0 0 isnot empty`

The same applies to check whether a position is empty.

### Edge matcher

The edge matcher can be used to test whether the specified position **is not** on the edge of your layer.

> [!WARNING]
> **It cannot be positive**, so is always be written `isnot edge`.

It is usefull to avoid the unwanted infinite repetition of an ornament on the border of a tile layer.

> [!NOTE]
> It is by default enabled in the [shape](Shape) command, so you don't have to specify conditions on each edge of border of your pattern.

### Generic matcher

The generic matcher allows you to test whether the tile at the given position matches one of the specified [tile matchers](Tile#tile-matcher). It can be written as follows:

```
<command>
    ...
    if <pos> <op> <tile matcher>
```

You can also test whether a position is occupied by one of a sequence of tiles by separating the different tiles in the sequence with pipe characters `|` (and optionaly whitespace):

```
<command>
    ...
    if <pos> <op> <tile matcher> | <tile matcher>
```

> [!NOTE]
> This is equivalent to the DDNet rules language in which you can use:
> ```
> <pos> INDEX <tile matcher> OR <tile matcher> OR ...
> ```

For instance, this will only execute the command if the tile at position `0 -1` (the top tile) is either `1+0` or `2+2`:

```
<command>
    ...
    if 0 -1 is 1+0 | 2+2
```

> [!NOTE]
> Tile matchers work most of the time the same way that [tiles](Tile), but:
> - they can have an [any direction wildcard](Tile#any-direction) `*` as direction
> - they can have an [outside index](Tile#outside-index) as index

> [!WARNING]
> Specifying only the index of a tile matcher (for example `3`) is a shortcut for tha any direction wildcard (`3*`) and not for the default direction `+0` (`3+0`) as in the case of a tile. See [tile matcher page](Tile#tile-matcher).
