
A condition consists in a [position](#position), a [test operator](#operator) and a [matcher](#matcher).

## Position

A position describes the relative position of the tile to meet the condition from the current tile. The first digit corresponds to the x-axis from left to right (`1` designates the tile on the right) and the second corresponds to the y-axis from up to down (`1` designates the tile below).

It has to match the regex `-?\d+ +-?\d+` (Java): eventually a minus character `-` followed by one or more digits from `0` to `9`, twice and seperated by one or more space characters ` `.

## Operator

The operator determines if the tile has to meet the condition or not for the command to be executed. If the operator is positive (`is`), the command will be executed only if the tile at the given position matches the matcher. Else, when the operator is negative (`isnot`), the tile at the given position has not to match the matcher for the command to be executed.

The operator has to match the regex `is|isnot` (Java): either the word `is` or the word `isnot`. It is case sensitive.

## Matcher

The matcher is the value that the tile at the given position has (or has not depending on the operator) to correspond for the command to be executed.

The regex is not direct because matchers are splitted into 3 types: full matcher, empty matcher and generic matcher. You can take a look at the [complete grammar](https://github.com/lomination/ddnettools/wiki/Home#grammar) if you want to have more information about the regex.

### Full and empty matchers

The full and empty matchers work the same way and can be grouped.
- The full matcher returns a true value if the tile at the specified position is full, meaning that the index of the tile has to be different than `0`. This matcher is written `full`
- The empty matcher is the opposite. It returns a true value when the tile at the given position is empty, meaning that its index is equal to `0`. This matcher is written `empty`

For example, to ensure that the current position is full you can use one of the following methods:
- `if 0 0 is full`
- `if 0 0 isnot empty`
- `if 0 0 full` (you can skip the operator in the case of full or empty matchers)

Same for the empty matcher.

### Generic matcher

The generic matcher allows you to test if a the tile at the given position correponds to one of the specified tiles.

For example, this condition will force the command to be executed only if the tile at the position `1 0` (the tile on the right) is `1+0`:
```
<command>
  if 1 0 is 1+0
```
You can test if a position is one of a sequence of tile by seperating the diferent tiles of this sequence with pipe charcaters `|` (and eventually white spaces). For example, this will execute the command only if the tile at the position `0 -1` (the tile on top) is either `1+0` or `2+2`:
```
<command>
  if 0 -1 is 1+0 | 2+2
```

To test if a tile is index `4` not depending on its direction, you can use the asterisk character (star) `*`. For example, `6*` is the same as `6+0 | 6+1 | 6+2 | 6+3 | 6-0 | 6-1 | 6-2 | 6-3`. Note that `6` is a shortcut for `6*` **only in a condition**. Otherwise, it is a shortcut for `6+0`. [More information about the directions](https://github.com/lomination/ddnettools/wiki/Tile#direction).

## Mutilple conditions

You can use multiple conditions on different positions by seperating them with an ampersand character `&`. For example:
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
