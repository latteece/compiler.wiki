A dictionary is used in [`using` statements](Commands#using-statement) to specify to what correspond the characters of a [pattern](Pattern). It associates each character with a [tile](Tile) or a [generic matcher](Condition#generic-matcher).

## Syntaxe

A dictionary consist of a sequence of pair of a character and a [tile](Tile) or a [generic matcher](Condition#generic-matcher) (with an [operator](Operator)), that are seperated by a newline and the adequate indentation (four spaces). The character and the tile (or generic matcher) must be seperated by an arrow `->` with optional spaces before and after.

For example:

```
shape
    ...
    using
        1 -> 1+0      // tile
        a -> 3        // tile
        # -> is 2-2   // tile matcher
        & -> isnot 3* // tile matcher
```

> [!WARNING]
> Tiles can be considered and used as tile matchers **but keep following the default direction of tiles**. For instance, `a` used in an [`on` statement](Commands#on-statement) will be interpreted as the tile `3+0` and then converted to the tile matcher `is 3+0` and not `is 3*`.

## Default values

By default, a dictionary conatains 3 elements which are:
- `.` that corresponds to a [full matcher](Condition#full-and-empty-matchers)
- `!` that corresponds to an [empty matcher](Condition#full-and-empty-matchers)
- `?` is a wildcard, i. e. no tile will be placed in the case of a [`apply` statement](Commands#apply-statement) and the given position won't be tested in the case of a [`on` statement](Commands#on-statement)

> [!NOTE]
> These elements cannot be overwritten. That's why a dictionary only takes [generic matchers](Condition#generic-matcher) as value and not the other matchers: there are already implemented as default values.
