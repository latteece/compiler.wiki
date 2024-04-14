Direction allows you to specify the orientation of a [tile](https://github.com/lomination/ddnettools/wiki/Tile). It has to be specified right after the index of a tile in most cases. It can also be as is in [rotate statement]().

## Operation

In the general case, a direction consists of a sign `+` or `-` and a number between `0` and `3` included. The operation of the direction on this form can be explained as follows.

### The sign

A tile can be represented by a square, on which we draw an arrow from top left corner to top right corner.

![dir plus zero](https://github.com/lomination/ddnettools/assets/92266764/60acbd30-836e-4e48-84f0-eb2ea0c689e6)

This is a tile with a default direction `+0`. When the sign is `-`, the arrow is reversed.

![dir minus zero](https://github.com/lomination/ddnettools/assets/92266764/216407a7-1e11-4939-a4fe-2f65aabccd56)

This is a tile with a direction `-0`. It corresponds to vertical flip noted `XFLIP` in DDNet rules language.

Note that `+0` and `-0` are not the same.

### The number

Then, you must add a number. This number will define the number of rotation
- clockwise: if the sign preceding the number is `+`
- anticlockwise: if the sing preceding the number is `-`

See examples [here](https://github.com/lomination/ddnettools/wiki/Direction#table).

## Usage

### Tile matcher

When a dir is used in a tile matcher in conditions (for example in [rotate statement]())

### Table

Here is a table of example with description, short explanation and conversion from/to DDNet rules language.

| Direction | Corresponding transformations | DDNet rules | Diagram |
|:---------:|:------------------------------|:------------|:-------:|
| `+0` | none | `NONE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/60acbd30-836e-4e48-84f0-eb2ea0c689e6" width="128"> |
| `+1` | clockwise rotation | `ROTATE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/b17ae830-f6ba-40ba-9cf2-f72718b34928" width="128"> |
| `+2` | clockwise rotation twice | `XFLIP YFLIP` | <img src="https://github.com/lomination/ddnettools/assets/92266764/67eb32f2-1ea6-4461-b13f-1fcbea36c2c3" width="128"> |
| `+3` | clockwise rotation three times | `XFLIP YFLIP ROTATE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/814097aa-88fa-4976-a631-ff0e09fd9f06" width="128"> |
| `-0` | vertical flip | `XFLIP` | <img src="https://github.com/lomination/ddnettools/assets/92266764/216407a7-1e11-4939-a4fe-2f65aabccd56" width="128"> |
| `-1` | vertical flip and anticlockwise rotation | `YFLIP ROTATE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/b8d5a070-dabe-4c75-936a-f81a11b04a0b" width="128"> |
| `-2` | vertical flip and anticlockwise rotation twice | `YFLIP` | <img src="https://github.com/lomination/ddnettools/assets/92266764/6eacfa27-b038-4045-9bae-1de9e3b8e09e" width="128"> |
| `-3` | vertical flip and anticlockwise rotation twice | `XFLIP ROTATE` | <img src="https://github.com/lomination/ddnettools/assets/92266764/4a587015-6fa4-4bb0-ac41-832af0b9d3b0" width="128"> |

