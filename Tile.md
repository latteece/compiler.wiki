A Tile is described by a index and a direction.

## Index

Its index correspond to its position on the selected tileset. It is noted in [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal).

You can see the index of a tile as the index of its column and the index of its row on the tileset. For example, the index `2e` correspond to the tile at:
- the third column, because we start counting **from zero** so `0` corresponds to first, `1` corresponds to second and `2` corresponds to third
- the fifteenth line, because in hexadecimal, `e` correspond to `14` and the index `14` corresponds to the fifteen line.

## Direction

Direction allows you to specify the orientation a tile. It has to be specified right after the index of a tile in most cases. It can also be as is in [rotate statement](https://github.com/lomination/ddnettools/wiki/Command#rotate-statement).

In the general case, a direction consists of a sign (`+` or `-`) and a digit between `0` and `3` included. The operation of the direction on this form can be explained as follows.

A tile can be represented by a square, on which we draw an arrow from top-left corner to top-right corner. This is a tile with a default direction `+0`.

![dir plus zero](https://github.com/lomination/ddnettools/assets/92266764/60acbd30-836e-4e48-84f0-eb2ea0c689e6)

When the sign is `-`, the arrow is reversed. This is a tile with a direction `-0`. It corresponds to vertical flip noted `XFLIP` in DDNet rules language.

![dir minus zero](https://github.com/lomination/ddnettools/assets/92266764/216407a7-1e11-4939-a4fe-2f65aabccd56)

Note that `+0` and `-0` are **not the same**.

Then, the digit define the number of rotation by 90 degrees
- clockwise: if the sign preceding the number is `+`
- anticlockwise: if the sing preceding the number is `-`

When no direction is specified after a tile, it is set by default to `+0`.

Here is a table of examples with more details.

| Direction | Corresponding transformations | Equivalent in DDNet rules | Diagram |
|:-:|:-|:-|:-:|
| `+0` | None | `NONE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/60acbd30-836e-4e48-84f0-eb2ea0c689e6" width="100"> |
| `+1` | Clockwise rotation | `ROTATE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/b17ae830-f6ba-40ba-9cf2-f72718b34928" width="100"> |
| `+2` | Clockwise rotation twice | `XFLIP YFLIP` | <img src="https://github.com/lomination/ddnettools/assets/92266764/67eb32f2-1ea6-4461-b13f-1fcbea36c2c3" width="100"> |
| `+3` | Clockwise rotation three times | `XFLIP YFLIP ROTATE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/814097aa-88fa-4976-a631-ff0e09fd9f06" width="100"> |
| `-0` | Horizontal flip | `XFLIP` | <img src="https://github.com/lomination/ddnettools/assets/92266764/216407a7-1e11-4939-a4fe-2f65aabccd56" width="100"> |
| `-1` | Horizontal flip and anticlockwise rotation | `YFLIP ROTATE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/b8d5a070-dabe-4c75-936a-f81a11b04a0b" width="100"> |
| `-2` | Horizontal flip and anticlockwise rotation twice | `YFLIP` | <img src="https://github.com/lomination/ddnettools/assets/92266764/6eacfa27-b038-4045-9bae-1de9e3b8e09e" width="100"> |
| `-3` | Horizontal flip and anticlockwise rotation twice | `XFLIP ROTATE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/4a587015-6fa4-4bb0-ac41-832af0b9d3b0" width="100"> |

### Tile Matcher case

When a tile is used in a condition, for example in an [if statement](https://github.com/lomination/ddnettools/wiki/Command#if-statement) of a [replace command](https://github.com/lomination/ddnettools/wiki/Replace), you can use `*` as a direction to match any direction. For example, `6*` is the same as `6+0 | 6+1 | 6+2 | 6+3 | 6-0 | 6-1 | 6-2 | 6-3`.

Note that in the case of a tile macther (tile used in a condition) and when no direction is specified, it is set by default to `*` **and not** `+0`. It works the same way in DDNet rules.
