A condition consists of a [position](#position), a [test operator](#operator) and a [matcher](#matcher). It allows a command to be executed on a certain position only if there are the specified tiles around this position.

You can use multiple conditions by separating them with an ampersand character `&`.

## Position

A position describes the relative position of the tile to satisfy the condition from the current tile. The first digit corresponds to the x-axis from left to right (`1` denotes the tile on the right) and the second digit corresponds to the y-axis from top to bottom (`1` denotes the tile below).

It must match the regex `-?\d+ +-?\d+` (Java): possibly a minus sign `-` followed by one or more digits from `0` to `9`, repeated twice and separated by one or more spaces.

## Operator

The operator determines wether the tile must match the condition or not for the command to be executed. If the operator is positive (`is`), the command is executed only if the tile at the given position matches the matcher. Otherwise, if the operator is negative (`isnot`), the tile at the given position must not match the matcher for the command to be executed.

The operator must match the regex `is|isnot` (Java): either the word `is` or the word `isnot`. It is case-sensitive.

## Matcher

The matcher is the value that the tile at the given position must match (or not, depending on the operator) for the command to be executed.

The regex is not direct because there are 3 types of matchers: the [full (or empty) matcher](#full-and-empty-matchers), the [edge matcher](#edge-matcher) and the [generic matcher](#generic-matcher). You can have a look at the [grammar](Home#grammar) if you want to have more information about the regular expressions.

### Full and empty matchers

The full and empty matchers work in the same way and can be grouped together.
- the full matcher returns a true value if the tile is full at the specified position, i.e. the index of the tile must be different from `0`. This matcher is written as `is full` (or `isnot empty`)
- the empty matcher is the opposite. It returns true if the page is empty at the given position, i.e. its index is equal to `0`. This matcher is written `is empty` (or `isnot full`)

For example, to ensure that the current position is full you can use one of the following methods:
- `if 0 0 is full`
- `if 0 0 isnot empty`

The same applies to the empty matcher.

### Edge matcher

The edge matcher can be used to test if the specified position is not on the edge of your layer. **It cannot be positive**, so can always be written `isnot edge`.

It is usefull to avoid the unwanted infinite repetition of an ornament on the border of a tile layer.

### Generic matcher

The generic matcher allows you to test wether the tile at the given position matches one of the specified tile matchers.

For example, this condition forces the command to be executed only if the tile at position `1 0` (the tile on the right) is `1+0` can be written `if 1 0 is 1+0`

You can also test wether a position is occupied by one of a sequence of tiles by separating the different tiles in the sequence with pipe characters `|` (and possibly whitespace). For example, this will only execute the command if the tile at position `0 -1` (the top tile) is either `1+0` or `2+2`: `if 0 -1 is 1+0 | 2+2`

To test wether there is a tile with a certain index at the given position, independently of its direction, you can use the asterisk character `*`. For example, `6*` is the same as `6+0 | 6+1 | 6+2 | 6+3 | 6-0 | 6-1 | 6-2 | 6-3`. Note that `6` is a shortcut for `6*` **only in the case of a tile matcher**. Otherwise it is a shortcut for `6+0`.

Finally, you can test wether a tile is outside of the layer by using minus one `-1` as index of the tile matcher or the `ouside` word. For instance, `if 0 1 isnot outside` ensures the specified command won't be executed on the bottom border of the layer.
