Direction allows you to specify the orientation of a tile. It has to be specified right after the index of a tile in most cases. It can also be as is in [rotate statement]().

## Operation

In the general case, a direction consists of a sign `+` or `-` and a number between `0` and `3` included. The operation of the direction on this form can be explained as follows.

### The sign

A tile can be represented by a square, on which we draw an arrow from top left corner to top right corner.

![dir plus zero](https://github.com/lomination/ddnettools/assets/92266764/c0732967-b2bd-4153-a1b3-2e45d160739f)

This is a tile with a default direction `+0`. When the sign is `-`, the arrow is reversed.

![dir minus zero](https://github.com/lomination/ddnettools/assets/92266764/b28e93c0-d33a-4fa9-97cd-67cfdfba03d4)

This is a tile with a direction `-0`. It corresponds to vertical flip noted `XFLIP` in DDNet rules language.

### The number

Then, you must add a number. This number will define the number of rotation
- clockwise: if the sign preceding the number is `+`
- anticlockwise: if the sing preceding the number is `-`


## Usage

### case of tm

### examples tab

| Direction | Corresponding transformations                  | DDNet rules          | Diagram |
|-----------|------------------------------------------------|----------------------|---------|
| `+0`      | none                                           | `NONE`               | see     |
| `+1`      | clockwise rotation                             | `ROTATE`             | see     |
| `+2`      | clockwise rotation twice                       | `XFLIP YFLIP`        | see     |
| `+3`      | clockwise rotation three times                 | `XFLIP YFLIP ROTATE` | see     |
| `-0`      | vertical flip                                  | `XFLIP`              | see     |
| `-1`      | vertical flip and anticlockwise rotation       | `YFLIP ROTATE`       | see     |
| `-2`      | vertical flip and anticlockwise rotation twice | `YFLIP`              | see     |
| `-3`      | vertical flip and anticlockwise rotation twice | `XFLIP ROTATE`       | see     |
