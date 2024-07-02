A tile is described by an [index](#index) and a [direction](#direction).

## Index

The index of a tile corresponds to its position in the selected tileset. It is **written in [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal).** It corresponds to its position on the tileset from left to right, from top to bottom.

> [!TIP]
> The index of a tile can be seen as its two dimensional position, i.e. the index of its row follows the index of its row on the tileset.
> 
> ![annotated grass main 0.7](https://github.com/lomination/Powerrules/assets/92266764/6204d9a5-9406-441c-9aaf-743fa513aa1e)
> 
> For example, the index `34` corresponds to the tile at:
> - the fourth row, because we start counting **from zero**, so `0` is the first, `1` the second and `2` the third and `3` the fourth
> - the fifth column, because `4` corresponds to the fifth column


## Direction

The direction allows you to specify the orientation of a tile. In most cases it must be specified immediately after the index of a tile. It can also be as it is in [rotate statement](Commands#rotate-statement).

A direction consists of a sign (`+` or `-`) and a number between `0` and `3`. The operation of the direction on this form can be explained as follows:

A tile can be represented by a square on which we draw an arrow from the upper left corner to the upper right corner. This is a tile with a default direction of `+0`.

[![](imgs/p0.svg)](imgs/p0.svg)

If the sign is `-`, the arrow is reversed. This is a tile with direction `-0`. It corresponds to a horizontal flip, marked `XFLIP` in the DDNet rules language.

[![](imgs/m0.svg)](imgs/m0.svg)

> [!NOTE]
> `+0` and `-0` are **not the same**.

The number then defines the number of 90 degree rotations
- clockwise: if the sign preceding the number is `+`
- anticlockwise: if the sign in front of the number is `-`

Here is a table of examples with more details.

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

> [!NOTE]
> If no direction is specified after a tile, it is set to `+0` by default.

## Tile matcher

A tile matcher is used to test whether the given position in the layer has a certain id and a certain direction (see [generic matcher](Condition#generic-matcher)). It is built as a tile, with a tile [index](#index) and a tile [direction](#direction). However, its index can be eihter a regular [tile index](#index) or an [outside index](#outside-index), and its direction, either a regular [tile direction](#direction) or an ['any direction' wildcard](#any-direction).

### Outside index

As mentioned above, **only in the case of a [tile matcher](#tile-matcher)**, an [index](#index) can also be `-1` or `outside` to test if the given [relative position](Condition#position) is not outside the layer.

For instance, the following condition tests whether the default/current position (`0 0`) is on the first line of the tile layer. To do so, it checks if the tile above it is outside the layer and if the tile at the position `0 0` is not outside the layer:

```
<command>
    ...
    if
        0 0 isnot outside &
        0 -1 is outside
```

### Any direction

As mentioned above, **only in the case of a [tile matcher](#tile-matcher)**, a [direction](#direction) can also be the `*` wildcard which means 'any direction'. It can be used to test if a given [relative position](Condition#position) contains a given tile regardless of its direction.

For instance, to check whether the default position (`0 0`) contains a tile with `6` as index, you can use:

```
<command>
    ...
    if 0 0 is 6*
```

> [!NOTE]
> `3*` is equivalent to `3+0 | 3+1 | 3+2 | 3+3 | 3-0 | 3-1 | 3-2 | 3-3` meaning that the command above can also be written as follows:
>
> ```
> <command>
>     ...
>     if 0 0 is 6+0 | 6+1 | 6+2 | 6+3 | 6-0 | 6-1 | 6-2 | 6-3
> ```
> However, this form should not be used because it is less easy to understand and slower to write.

> [!WARNING]
> **Only in the case of tile matchers**, not specifying the direction will result in `*` and not `+0` (as the tile's default direction). It means that `if <pos> is 6` is the same as `if <pos> is 6*` but not as `if <pos> is 6+0`. In the latter case, the direction of the tile at the given position will be checked (to ensure that it is equal to `+0`).
