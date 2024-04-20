A condition consists of a [position](#position), a [test operator](#operator) and a [matcher](#matcher).

## Position

A position describes the relative position of the tile to satisfy the condition from the current tile. The first digit corresponds to the x-axis from left to right (`1` denotes the tile on the right) and the second digit corresponds to the y-axis from top to bottom (`1` denotes the tile below).

It must match the regex `-?\d+ +-?\d+` (Java): possibly a minus sign `-` followed by one or more digits from `0` to `9`, repeated twice and separated by one or more spaces ` `.

## Operator

The operator determines whether the tile must match the condition or not for the command to be executed. If the operator is positive (`is`), the command is executed only if the tile at the given position matches the matcher. Otherwise, if the operator is negative (`isnot`), the tile at the given position must not match the matcher for the command to be executed.

The operator must match the regex `is|isnot` (Java): either the word `is` or the word `isnot`. It is case-sensitive.

## Matcher

The matcher is the value that the tile at the given position must match (or not, depending on the operator) for the command to be executed.

The regex is not direct because there are 3 types of matchers: full matcher, empty matcher and generic matcher. You can have a look at the [grammar](https://github.com/lomination/ddnettools/wiki/Home#grammar) if you want to have more information about the regex.

### Full and empty matchers

The full and empty matchers work in the same way and can be grouped together.
- the full matcher returns a true value if the page is full at the specified position, i.e. the index of the page must be different from `0`. This matcher is written as `full`
- the empty matcher is the opposite. It returns true if the page is empty at the given position, i.e. its index is equal to `0`. This matcher is written `empty`

For example, to ensure that the current position is full you can use one of the following methods:
- `if 0 0 is full`
- `if 0 0 isnot empty`
- `if 0 0 full` (you can skip the operator in the case of full or empty matchers)

The same applies to the empty matcher.

### Generic matcher

The generic matcher allows you to test whether the tile at the given position matches one of the specified tiles.

For example, this condition forces the command to be executed only if the tile at position `1 0` (the tile on the right) is `1+0`:

```
<command>
  if 1 0 is 1+0
```

You can also test whether a position is occupied by one of a sequence of tiles by separating the different tiles in the sequence with pipe characters `|` (and possibly whitespace). For example, this will only execute the command if the tile at position `0 -1` (the top tile) is either `1+0` or `2+2`:

```
<command>
  if 0 -1 is 1+0 | 2+2
```

To test whether a tile with index `4` is independent of its direction, you can use the asterisk character `*`. For example, `6*` is the same as `6+0 | 6+1 | 6+2 | 6+3 | 6-0 | 6-1 | 6-2 | 6-3`. Note that `6` is a shortcut for `6*` **only in one condition**. Otherwise it is a shortcut for `6+0`. [Find out more about directions](https://github.com/lomination/ddnettools/wiki/Tile#direction).

## Mutilple conditions

You can use multiple conditions on different positions by separating them with an ampersand character `&`. For example:

```
<command>
  if 0 0 is full & 0 1 is 3
```

```
<command>
  if
    0 0 is empty &
    0 1 is full &
    0 -1 is full
```
