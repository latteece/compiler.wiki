A tile is described by an [index](#index) and a [direction](#direction).

## Index

The index of a tile corresponds to its position in the selected tileset. It is written in [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal).

The index of a tile can be seen as its position, i.e. the index of its column follows the index of its row on the tileset. For example, the index `34` corresponds to the tile at
- the fourth column, because we start counting **from zero**, so `0` is the first, `1` the second and `2` the third and `3` the fourth
- the fifth row, because `4` corresponds to the fifth row

![annotated grass main 0.7](https://github.com/lomination/Powerrules/assets/92266764/6204d9a5-9406-441c-9aaf-743fa513aa1e)

## Direction

Direction allows you to specify the orientation of a tile. In most cases it must be specified immediately after the index of a tile. It can also be as it is in [rotate statement](Command#rotate-statement). In the general case, a direction consists of a sign (`+` or `-`) and a number between `0` and `3`. The operation of the direction on this form can be explained as follows. If no direction is specified after a tile, it is set to `+0` by default.

A tile can be represented by a square on which we draw an arrow from the upper left corner to the upper right corner. This is a tile with a default direction of `+0`.

![dir plus zero](https://github.com/lomination/Powerrules/assets/92266764/60acbd30-836e-4e48-84f0-eb2ea0c689e6)

If the sign is `-`, the arrow is reversed. This is a tile with direction `-0`. It corresponds to a horizontal flip, marked `XFLIP` in the DDNet rules language.

![dir minus zero](https://github.com/lomination/Powerrules/assets/92266764/216407a7-1e11-4939-a4fe-2f65aabccd56)

Note that `+0` and `-0` are **not the same**.

The number then defines the number of 90 degree rotations
- clockwise: if the sign preceding the number is `+`
- anticlockwise: if the sign in front of the number is `-`

Here is a table of examples with more details.

| Direction | Corresponding transformations                    | Equivalent in DDNet rules |                                                        Diagram                                                        |
| :-------: | :----------------------------------------------- | :------------------------ | :-------------------------------------------------------------------------------------------------------------------: |
|   `+0`    | None                                             | `NONE`                    | <img src="https://github.com/lomination/Powerrules/assets/92266764/60acbd30-836e-4e48-84f0-eb2ea0c689e6" width="100"> |
|   `+1`    | Clockwise rotation                               | `ROTATE`                  | <img src="https://github.com/lomination/Powerrules/assets/92266764/b17ae830-f6ba-40ba-9cf2-f72718b34928" width="100"> |
|   `+2`    | Clockwise rotation twice                         | `XFLIP YFLIP`             | <img src="https://github.com/lomination/Powerrules/assets/92266764/67eb32f2-1ea6-4461-b13f-1fcbea36c2c3" width="100"> |
|   `+3`    | Clockwise rotation three times                   | `XFLIP YFLIP ROTATE`      | <img src="https://github.com/lomination/Powerrules/assets/92266764/814097aa-88fa-4976-a631-ff0e09fd9f06" width="100"> |
|   `-0`    | Horizontal flip                                  | `XFLIP`                   | <img src="https://github.com/lomination/Powerrules/assets/92266764/216407a7-1e11-4939-a4fe-2f65aabccd56" width="100"> |
|   `-1`    | Horizontal flip and anticlockwise rotation       | `YFLIP ROTATE`            | <img src="https://github.com/lomination/Powerrules/assets/92266764/b8d5a070-dabe-4c75-936a-f81a11b04a0b" width="100"> |
|   `-2`    | Horizontal flip and anticlockwise rotation twice | `YFLIP`                   | <img src="https://github.com/lomination/Powerrules/assets/92266764/6eacfa27-b038-4045-9bae-1de9e3b8e09e" width="100"> |
|   `-3`    | Horizontal flip and anticlockwise rotation twice | `XFLIP ROTATE`            | <img src="https://github.com/lomination/Powerrules/assets/92266764/4a587015-6fa4-4bb0-ac41-832af0b9d3b0" width="100"> |
