A Tile is described by a index and a direction.

## Index

Its index correspond to its position on the mapres (the image you use for your tile layer). It is noted in [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal). You can see the index as the number of the column and the number of the row of your tile in the image. For example, the index `2e` correspond to the tile at:
- the third column, because we start counting **from zero** so `0` corresponds to first, `1` corresponds to second and `2` corresponds to third
- the fifteenth line, because in hexadecimal, `e` correspond to `14` and the index `14` corresponds to the fifteen line.

## Direction

### General case

In the general case, the direction is given by a sign (`+` or `-`) and a number between `0` and `3` (included). To learn more about how it works, see [this](https://github.com/lomination/ddnettools/wiki/Direction).

Note that when no direction is specified, it is set by default to `+0`.

### Tile Matcher case

When a tile is used in a condition, for example in an [if statement]() of a [replace command](), you can use `*` as a direction to match any direction. For example, `6*` is the same as `6+0 | 6+1 | 6+2 | 6+3 | 6-0 | 6-1 | 6-2 | 6-3`.