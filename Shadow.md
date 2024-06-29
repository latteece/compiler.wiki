The shadow command allows you to easilly create freeze-like or grass-like shapes by specifying the indices of the various tiles used in these shapes.

## Statements

| Statement                                                   |                    Required                     | Parameter                                      | Explaination                                                                                                                                             | Example                        |
| :---------------------------------------------------------- | :---------------------------------------------: | :--------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------- |
| [`with` statement](Commands#with-statement)                 | &#128994; <span style="color:green">Yes</span>  | A non-empty sequence of [tile](Tile)           | The tiles that correspond to particular positions in freeze-like or grass-like shapes                                                                    | `with 1+0`                     |
| [`withexternal` statement](Commands#withexternal-statement) | &#129000; <span style="color:yellow">Opt</span> | A non-empty sequence of [tile](Tile)           | The tiles that correspond to particular positions in freeze-like or grass-like shapes                                                                    | `withexternal 1+0`             |
| [`withinternal` statement](Commands#withinternal-statement) | &#129000; <span style="color:yellow">Opt</span> | A non-empty sequence of [tile](Tile)           | The tiles that correspond to particular positions in freeze-like or grass-like shapes                                                                    | `withinternal 1+0`             |
| [`if` statement](Commands#if-statement)                     | &#129000; <span style="color:yellow">Opt</span> | A non-empty sequence of [condition](Condition) | The command will only place tiles if all conditions are met. By default, no conditions are required for the command to place tiles                       | `if 0 0 is full & 1 0 isnot 8` |
| [`mode` statement](Commands#mode-statement)                 | &#129000; <span style="color:yellow">Opt</span> | A shadow [mode](Mode)                          | This determines whether smoother external corners should be placed (`soft`) or not (`normal`). By default, is is set to `normal` so they are not placed. | `mode soft`                    |

The default `d` tiles in the `with` statement, the external `e` tiles in the `withexternal` statement and the internal `i` tiles in the `withinternal` statement must follow the order of the following table. This order may depend on the mode of the shadow. For example, `e3` adn `e5` must be skipped when the mode statement is set to `soft`. The table also shows examples of the two main situations of the usage of the shadow command (a grass main tileset: `grass_main_0.7.png`, and a freeze tileset: `amazing_freeze.png`).

|      Mode       | Description                                                                                  |             Diagram             | Placed rotations                                      |                               `grass_main_0.7.png`                                |                               `amazing_freeze.png`                                |
| :-------------: | :------------------------------------------------------------------------------------------- | :-----------------------------: | :---------------------------------------------------- | :-------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------: |
| Default (`d1`)  | A full tile with no borders (square)                                                         | [![](imgs/d1.svg)](imgs/d1.svg) | `+0`                                                  |  [![](imgs/grass_main_0.7/d1-1p0.png)](imgs/grass_main_0.7/d1-1p0.png)<br>`1+0`   |  [![](imgs/amazing_freeze/d1-1p0.png)](imgs/amazing_freeze/d1-1p0.png)<br>`1+0`   |
| Default (`d2`)  | A full tile with a border on the nothern side (T)                                            | [![](imgs/d2.svg)](imgs/d2.svg) | `+0` `+1` `+2` `+3`                                   | [![](imgs/grass_main_0.7/d2-14p1.png)](imgs/grass_main_0.7/d2-14p1.png)<br>`14+1` |  [![](imgs/amazing_freeze/d2-1p0.png)](imgs/amazing_freeze/d2-1p0.png)<br>`1+0`   |
| Default (`d3`)  | A full tile with borders on the northern and western sides (angle)                           | [![](imgs/d3.svg)](imgs/d3.svg) | `+0` `+1` `+2` `+3`                                   | [![](imgs/grass_main_0.7/d3-24p1.png)](imgs/grass_main_0.7/d3-24p1.png)<br>`24+1` | [![](imgs/amazing_freeze/d3-20p0.png)](imgs/amazing_freeze/d3-20p0.png)<br>`20+0` |
| Default (`d4`)  | A full tile with borders on the eastern and western sides (pipe)                             | [![](imgs/d4.svg)](imgs/d4.svg) | `+0` `+1`                                             | [![](imgs/grass_main_0.7/d4-75p1.png)](imgs/grass_main_0.7/d4-75p1.png)<br>`75+1` |  [![](imgs/amazing_freeze/d4-1p0.png)](imgs/amazing_freeze/d4-1p0.png)<br>`1+0`   |
| Default (`d5`)  | A full tile with borders on the northern, eastern and western sides (end)                    | [![](imgs/d5.svg)](imgs/d5.svg) | `+0` `+1` `+2` `+3`                                   | [![](imgs/grass_main_0.7/d5-76p2.png)](imgs/grass_main_0.7/d5-76p2.png)<br>`76+2` | [![](imgs/amazing_freeze/d5-30p0.png)](imgs/amazing_freeze/d5-30p0.png)<br>`30+0` |
| Default (`d6`)  | A full tile with borders on each of the sides (ball)                                         | [![](imgs/d6.svg)](imgs/d6.svg) | `+0`                                                  | [![](imgs/grass_main_0.7/d6-52p0.png)](imgs/grass_main_0.7/d6-52p0.png)<br>`52+0` | [![](imgs/amazing_freeze/d6-50p0.png)](imgs/amazing_freeze/d7-50p0.png)<br>`50+0` |
| Default (`d7`)  | A full tile with borders on each of the sides and a filled top-left corner                   | [![](imgs/d7.svg)](imgs/d7.svg) | None (normal mode)<br>`+0` `+1` `+2` `+3` (soft mode) |                                                                                   | [![](imgs/amazing_freeze/d7-40p1.png)](imgs/amazing_freeze/d7-40p1.png)<br>`40+1` |
| Default (`d8`)  | A full tile with borders on each of the sides and filled top-left and bottom-right corners   | [![](imgs/d8.svg)](imgs/d8.svg) | None (normal mode)<br>`+0` `+1` (soft mode)           |                                                                                   | [![](imgs/amazing_freeze/d8-60p0.png)](imgs/amazing_freeze/d8-60p0.png)<br>`60+0` |
| External (`e1`) | An empty tile with one filled extern corner on the north-west corner                         | [![](imgs/e1.svg)](imgs/e1.svg) | `+0` `+1` `+2` `+3`                                   |                                                                                   | [![](imgs/amazing_freeze/e1-21p0.png)](imgs/amazing_freeze/e1-21p0.png)<br>`21+0` |
| External (`e2`) | An empty tile with two filled extern corners on the north-east and north-west corners        | [![](imgs/e2.svg)](imgs/e2.svg) | `+0` `+1` `+2` `+3`                                   |                                                                                   | [![](imgs/amazing_freeze/e2-31p0.png)](imgs/amazing_freeze/e2-31p0.png)<br>`31+0` |
| External (`e3`) | An empty tile with four filled extern corners on each of the corners                         | [![](imgs/e3.svg)](imgs/e3.svg) | `+0` `+1` `+2` `+3` (normal mode)<br>None (soft mode) |                                                                                   | [![](imgs/amazing_freeze/e3-41p0.png)](imgs/amazing_freeze/e3-41p0.png)<br>`41+0` |
| External (`e4`) | An empty tile with four filled extern corners on each of the corners                         | [![](imgs/e4.svg)](imgs/e4.svg) | `+0`                                                  |                                                                                   | [![](imgs/amazing_freeze/e4-51p0.png)](imgs/amazing_freeze/e4-51p0.png)<br>`51+0` |
| External (`e5`) | An empty tile with four filled extern corners on each of the corners                         | [![](imgs/e5.svg)](imgs/e5.svg) | `+0` `+1` (normal mode)<br>None (soft mode)           |                                                                                   | [![](imgs/amazing_freeze/e5-61p0.png)](imgs/amazing_freeze/e5-61p0.png)<br>`61+0` |
| Internal (`i1`) | `d1` with one unfilled intern corner on the north-west corner                                | [![](imgs/i1.svg)](imgs/i1.svg) | `+0` `+1` `+2` `+3`                                   | [![](imgs/grass_main_0.7/i1-35p2.png)](imgs/grass_main_0.7/i1-35p2.png)<br>`35+2` |                                                                                   |
| Internal (`i2`) | `d1` with two unfilled intern corners on the north-west and north-east corners               | [![](imgs/i2.svg)](imgs/i2.svg) | `+0` `+1` `+2` `+3`                                   | [![](imgs/grass_main_0.7/i2-85p2.png)](imgs/grass_main_0.7/i2-85p2.png)<br>`85+2` |                                                                                   |
| Internal (`i3`) | `d1` with two unfilled intern corners on the north-west and south-east corners               | [![](imgs/i3.svg)](imgs/i3.svg) | `+0` `+1`                                             | [![](imgs/grass_main_0.7/i3-b1p3.png)](imgs/grass_main_0.7/i3-b1p3.png)<br>`b1+3` |                                                                                   |
| Internal (`i4`) | `d1` with three unfilled intern corners on the north-west, north-east and south-east corners | [![](imgs/i4.svg)](imgs/i4.svg) | `+0` `+1` `+2` `+3`                                   | [![](imgs/grass_main_0.7/i4-b2p0.png)](imgs/grass_main_0.7/i4-b2p0.png)<br>`b2+0` |                                                                                   |
| Internal (`i5`) | `d1` with four unfilled intern corners on each of the corners                                | [![](imgs/i5.svg)](imgs/i5.svg) | `+0`                                                  | [![](imgs/grass_main_0.7/i5-b0p1.png)](imgs/grass_main_0.7/i5-b0p1.png)<br>`b0+1` |                                                                                   |
| Internal (`i6`) | `d2` with one unfilled intern corner on the south-west corner                                | [![](imgs/i6.svg)](imgs/i6.svg) | `+0` `+1` `+2` `+3` `-0` `-1` `-2` `-3`               | [![](imgs/grass_main_0.7/i6-60p1.png)](imgs/grass_main_0.7/i6-60p1.png)<br>`60+1` |                                                                                   |
| Internal (`i7`) | `d2` with two unfilled intern corners on the south-west and south-east corners               | [![](imgs/i7.svg)](imgs/i7.svg) | `+0` `+1` `+2` `+3`                                   | [![](imgs/grass_main_0.7/i7-b4p0.png)](imgs/grass_main_0.7/i7-b4p0.png)<br>`b4+0` |                                                                                   |
| Internal (`i8`) | `d3` with one unfilled intern corner on the south-east corner                                | [![](imgs/i8.svg)](imgs/i8.svg) | `+0` `+1` `+2` `+3`                                   | [![](imgs/grass_main_0.7/i8-b3p1.png)](imgs/grass_main_0.7/i8-b3p1.png)<br>`b3+1` |                                                                                   |

You can give less than the expected number of tiles in the `with`, `withexternal` and `withinternal` statement, for instance by giving only `d1`, `d2` and `d3` to make a simple grass main. The following tile slots (`d4`, `d5` and `d6` in the example) will be ignored. If you would like to skip a tile slot, you can give a tile by default like the `d1` in the slot you would like to skip.

For instance, these are the right way to use the shadow command:

```
shadow
    with <d1> <d2> <d3>
    if o is full
```

```
shadow
    with
        <d1> <d2> <d3> <d4> <d5> <d6>
    withinternal
        <i1> <i2> <i3> <i4> <i5> <i6> <i7> <i8>
    if
        o is full &
```

## Examples

Here are the complete form of the example of the table above:

```
// grass_main_0.7.png tileset
shadow
    with
        1+0 14+1 24+1 75+1 76+2 52+0
    withinternal
        35+2 85+2 b0+1 b1+3 b2 b3+1 60+1 b4+0
    if 0 0 is full
    mode normal
```

```
// amazing_freeze.png tileset

[normal]

shadow
    with
        1+0 1+0 20+0 1+0 30+0 50+0
    withexternal
        21+0 31+0 41+0 51+0 61+1
    if
        0 0 is full &
        // consider external corners as empty tiles:
        0 0 isnot 21* | 31* | 41* | 51* | 61*
    mode normal

[soft]

shadow
    with
        1+0 1+0 20+0 1+0 30+0 50+0 40+1 60+0
    withexternal
        21+0 31+0 51+0
    if
        0 0 is full &
        // consider external corners as empty tiles:
        0 0 isnot 21* | 31* | 41* | 51* | 61*
    mode soft
```

Note that due to a bug in the DDNet client, external corners may not be rendered in the editor when the rule is applied. An issue has been opened [here](https://github.com/ddnet/ddnet/issues/8134).
