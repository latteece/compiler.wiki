## Intro

*Tip: if you are searching for rules for a specific tileset, make sure nobody done what you are looking for before!*

In this tutorial, we will assume that you have experience of mapping with the DDNet client editor. It is recommanded to know what are tilesets and tile layers and how rules work in general.

Before starting, here are some remarks you should know about:
- indexes of tiles are **always** written using [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal)
- there are two types of comments, check out the [comment page](https://github.com/lomination/ddnettools/wiki/Comment#warning)
- the language is case sensitive, I recomend not using upper case characters except eventually in comments or in the name of a [macro](https://github.com/lomination/ddnettools/wiki/Macro)
- description of tile directions is different. See the [direction page](https://github.com/lomination/ddnettools/wiki/Dir) to learn more about it

Table of contents:
- [Intro](#intro)
- [Macros](#macros)
  - [Concrete examples](#concrete-examples)
- [Rules](#rules)
  - [Default tile](#default-tile)
  - [Commands](#commands)
    - [Replace command](#replace-command)
    - [Shadow command](#shadow-command)
    - [Comment (command)](#comment-command)

## Macros

The Powerrule language introduces macros. I'll give a summary of how to use them, bu you can learn more about their usage in details [here](https://github.com/lomination/ddnettools/wiki/Macros).

In computer programming, a macro is a rule or pattern that specifies how a certain input should be mapped to a replacement output. In our case, a macro can replace any object from a sequence of command to a single tile. They can make writting much more easier, clearer and faster. Macros are optional but if you choose to use them, you must define your macros **at the beginning** of your Powerrules file.

You can define a macro with the following syntax:
```
def myFirstMacro =
"# this macro adds a little comment to your rules"
```
As you can see above, a macro can be defined using the keyword `def`. You have to give it a name that can contains letters but also underscores `_` and numbers as long as the name does not conatain space character. Then, to define its content, you should use `=`, eventually return to line, and write its content between double quotes `"`. Its content is the string with which its call will be replaced.

In this example, you can call this macro in your rules, and also in the content of other macros, by writing `$myFirstMacro`. The dollar character is needed for the call to be remplaced. Here, `$myFirstMacro` will be replaced by `# this macro adds a little comment to your rules`.

Be aware of what will be replaced and where. For example, according to the rules of the [comment](https://github.com/lomination/ddnettools/wiki/Comment), you have to call this macro on a new line.

Macros can also have parameters. You can add them in the definition of a macro after its name and between parentheses `(` and `)` as follows:
```
def mySecondMacro(p1,p2) = "<p1> and <p2>"
```
The name of macro parameters can contain any character except new line characters and commas `,` because they are seperated with them. Therefore, if you use `p1, p2` as parameters, the first parameter will be named `p1` and the second <code>&nbsp;p2</code>.

To call this macro, you can use `$mySecondMacro(funny,brave)`. This will be replaced by `funny and brave`.

### Concrete examples

More concretely, the macros can be used for different purpose:
- `def resetWith(tile) = "replace with <tile> if 0 0 is full"` allows you to place a tile wherever there is a full tile. This is often used at the beginning of the rules
- `def DefaultRule = "  if 0 0 is full"` allows you to ensure that a command will not place tile everywhere

## Rules

Once you have (eventually) defined your macros, you can write the your rules. Just before starting, the commands that we will see often use a two-stage process. To do this, they need a default tile.

### Default tile

The default tile is a tile that will be used for intermediate process by the commands of your rules. It will never (it should never) appear at the end of the execution of the command and therefore of the rule.

It is important to ensure that the default tile won't be used anywhere except for this purpose. By default it is set to `ff-3` (`255 XFLIP ROTATE`) because this tile is rarely used in tilesets. Please always ensure that it is not used by the tileset. If it is, set it between your macros (or the start of the file if there is none) and your rules, to an empty slot of the tileset.

To set it, use a colon character `:` followed by the desired tile. For example, you can set it to index `a2` by simply using:
```
:a2
```

### Commands

Rules work the same way that in DDNet rules. You sould give them a name using brackets `[` and `]`. Then, you can add [commands](https://github.com/lomination/ddnettools/wiki/Command). Commands are structured in statements as follows:

| Command | [With statement](https://github.com/lomination/ddnettools/wiki/Command#with-statement) | [If statement](https://github.com/lomination/ddnettools/wiki/Command#if-statement) | [Random statement](https://github.com/lomination/ddnettools/wiki/Command#random-statement) | [Rotate statement](https://github.com/lomination/ddnettools/wiki/Command#rotate-statement) | [Type statement](https://github.com/lomination/ddnettools/wiki/Command#type-statement) |
|:-|:-:|:-:|:-:|:-:|:-:|
| [`replace`](https://github.com/lomination/ddnettools/wiki/Replace) | <span style="color:green">Yes</span> | <span style="color:yellow">Opt</span> | <span style="color:yellow">Opt</span> | <span style="color:yellow">Opt</span> | <span style="color:red">No</span> |
| [`shadow`](https://github.com/lomination/ddnettools/wiki/Replace) | <span style="color:green">Yes</span> | <span style="color:yellow">Opt</span> | <span style="color:red">No</span> | <span style="color:red">No</span> | <span style="color:yellow">Opt</span> |

*[Comment](https://github.com/lomination/ddnettools/wiki/Comment) is not in the table because it is the only command not to be structured in statements.*

The statements must be **in order**, the one in which they are in the table above.

#### Replace command

The [replace command](https://github.com/lomination/ddnettools/wiki/Replace) is similar to the `Index` statement in DDNet rules. It is also the "main" and probably the most used command of Powerrules.

| Statement | Required | Parameter | Explaination | Example |
|:-|:-:|:-|:-|:-|
| [With statement](https://github.com/lomination/ddnettools/wiki/Command#with-statement) | <span style="color:green">Yes</span> | A non-empty sequence of [tile](https://github.com/lomination/ddnettools/wiki/Tile) | When one tile is given as parameter, the command will place this tile. When more are given, every time it will place a tile, it will choose a random tile among the given tiles and place it | `with 1+0` |
| [If statement](https://github.com/lomination/ddnettools/wiki/Command#if-statement) | <span style="color:yellow">Opt</span> | A non-empty sequence of [condition](https://github.com/lomination/ddnettools/wiki/Condition) | The command will place the specified tile only if all of the conditions are met. By default, there is no condition required for the command to place tiles | `if 0 0 is full & 1 0 is empty` |
| [Random statement](https://github.com/lomination/ddnettools/wiki/Command#random-statement) | <span style="color:yellow">Opt</span> | A probability (between `0` and `1`) or a percentage of chance (between `0` and `100`) followed by a percent character `%` | The probability of the command to place a tile. The default value is `100%`, meaning that the command always places tile when the given conditions are met | `random 25%` |
| [Rotate statement](https://github.com/lomination/ddnettools/wiki/Command#rotate-statement) | <span style="color:yellow">Opt</span> | A non-empty sequence of [direction](https://github.com/lomination/ddnettools/wiki/Tile#direction) | When only one direction is given, the command will place the given tile rotated by this direction. Otherwise, it will place the given tile rotated by a random direction among the given directions. By default, contains only the default direction `+0` that corresponds to no transformation | `rotate +0 +1 +2 +3` |

Be careful as **there is no default rule** (for those experienced with DDNet rules language). It means that if no condition is given, the replace command will place tiles on each of the tiles of your layer! This means `0 0 is full` will often be used as condition for the command to replace only tiles filled by the mapper in the editor.

Note that multiple tiles in the with statement can give the same result as multiple dirs in the rotate statement. I recommand to use the rotate statement rather than the with statement in this case. For example, the following two options are equal:
- `with 1+0 1+1` and no rotate statement (or `rotate +0` which is the default value)
- `with 1+0` and `rotate +0 +1`

Some examples:

| Example | Equivalent in DDNet rules | Behaviour description |
|:-|:-|:-|
| <pre>replace<br>  with 1</pre> | <pre>Index 1 NONE<br>NoDefaultRule</pre> | Place the tile `1+0` everywhere on the selected tile layer |
| <pre>replace<br>  with 1<br>  if 0 0 is full</pre> | <pre>Index 1 NONE</pre> | Place the tile `1+0` wherever there is a full tile |
| <pre>replace<br>  with 1 2 3<br>if 0 0 is full &<br>    0 0 isnot 4 \| 5</pre> | ... | ... |

Note that interior corners may not render in the editor when the rule is applied because of a bug in the DDNet client. An issue has been opened [here](https://github.com/ddnet/ddnet/issues/8134).

#### Shadow command

The [shadow command](https://github.com/lomination/ddnettools/wiki/Shadow) can be used for more specific cases. It can be used to make freeze-like or grass-like shapes by specifying the indexes of the different tiles used in those shapes.

| Statement | Required | Parameter | Explaination | Example |
|:-|:-:|:-|:-|:-|
| [With statement](https://github.com/lomination/ddnettools/wiki/Command#with-statement) | <span style="color:green">Yes</span> | A non-empty sequence of [tile](https://github.com/lomination/ddnettools/wiki/Tile) | The tiles that correspond to specefic positions in freeze-like or grass-like shapes | `with 1+0` |
| [If statement](https://github.com/lomination/ddnettools/wiki/Command#if-statement) | <span style="color:yellow">Opt</span> | A non-empty sequence of [condition](https://github.com/lomination/ddnettools/wiki/Condition) | The command will place tiles only if all of the conditions are met. By default, there is no condition required for the command to place tiles | `if 0 0 is full & 1 0 isnot 8` |
| [Type statement](https://github.com/lomination/ddnettools/wiki/Command#type-statement) | <span style="color:yellow">Opt</span> | A shadow type under the form: `+` or `-`, `e`, `+` or `-` and `i` | Determines if extern (`e`) or intern (`i`) corners are wanted (`+`) or not (`-`). By default, the command only places basic tiles and not intern or extern corners. | `type -e+i` |

Tiles in the with statement must follow the order of this table. This order depends on the type of the shadow, for example, `e1`, `e2` and `e3` can be skipped if the type statement is set to `-e+i`. There are examples of the two main situations of the usage of the shadow command in the table.

| Type | N° | Code | Description | Diagram | Grassmain image | Grassmain tile | Freeze image | Freeze tile |
|:-|:-:|:-:|:-|:-:|:-:|:-:|:-:|:-:|
| Default | 1 | `d1` | A full tile with no borders (square) | <img src="https://github.com/lomination/ddnettools/assets/92266764/c481a065-85dd-4762-9edb-cdb13af3c2c9" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/beb87875-d12f-49aa-9194-2dfb7ce8c55e" width="60"> | `1+0` | <img src="https://github.com/lomination/ddnettools/assets/92266764/a910a8a5-be77-48d8-9665-56450baf9b81" width="60"> | `1+0` |
| Default | 2 | `d2` | A full tile with a border on the nothern side (T) | <img src="https://github.com/lomination/ddnettools/assets/92266764/dd997dfb-9b41-43ed-bf0f-02563bf4c5f1" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/e96c9980-1e53-4c35-a3af-bcd9f9348005" width="60"> | `14+1` | <img src="https://github.com/lomination/ddnettools/assets/92266764/a910a8a5-be77-48d8-9665-56450baf9b81" width="60"> | `1+0` |
| Default | 3 | `d3` | A full tile with borders on the eastern and western sides (pipe) | <img src="https://github.com/lomination/ddnettools/assets/92266764/a61996a9-a743-4e77-aef3-ef1427aa12ca" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/991be2a9-a721-4b01-b52f-0af46856a6f4" width="60"> | `75+1` | <img src="https://github.com/lomination/ddnettools/assets/92266764/a910a8a5-be77-48d8-9665-56450baf9b81" width="60"> | `1+0` |
| Default | 4 | `d4` | A full tile with borders on the northern and western sides (angle) | <img src="https://github.com/lomination/ddnettools/assets/92266764/ede3b872-d2f8-4012-adf5-680102d26ee2" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/f4580e76-e549-4fb3-ba37-cd1b6f54fb40" width="60"> | `24+1` | <img src="https://github.com/lomination/ddnettools/assets/92266764/2b9882cd-5a93-4d44-a8b1-e046184a0cc3" width="60"> | `20+0` |
| Default | 5 | `d5` | A full tile with borders on the northern, eastern and western sides (end) | <img src="https://github.com/lomination/ddnettools/assets/92266764/45e3a43e-b71e-415c-919b-746ed59a3a10" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/ca977297-1d0d-4cdb-8534-4588f5f01c07" width="60"> | `76+2` | <img src="https://github.com/lomination/ddnettools/assets/92266764/638b64fc-0251-4937-ad17-d319d65be170" width="60"> | `30+0` |
| Default | 6 | `d6` | A full tile with borders on each of the sides (ball) | <img src="https://github.com/lomination/ddnettools/assets/92266764/d5671f5c-6144-487c-8d84-50140b4f5655" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/3e429783-6f56-404d-b623-fdaef57cc5fb" width="60"> | `52+0` | <img src="https://github.com/lomination/ddnettools/assets/92266764/bf8a1671-a0a3-43d0-bee0-44445ec83ab2" width="60"> | `50+0` |
| Exterior | 1 | `e1` | An empty tile with one filled extern corner on the north-west corner | <img src="https://github.com/lomination/ddnettools/assets/92266764/71e78c16-1efd-4d9f-aef5-940b71936302" width="100"> || None | <img src="https://github.com/lomination/ddnettools/assets/92266764/74a83350-0d31-42cc-ba5b-f6cc63e26913" width="60"> | `21+0` |
| Exterior | 2 | `e2` | An empty tile with two filled extern corners on the north-east and north-west corners | <img src="https://github.com/lomination/ddnettools/assets/92266764/f2de995c-526d-4910-9cd6-3e3495206dbb" width="100"> || None | <img src="https://github.com/lomination/ddnettools/assets/92266764/2c1df88a-a6ca-4a80-b2c4-13024f452aac" width="60"> | `31+0` |
| Exterior | 3 | `e3` | An empty tile with four filled extern corners on each of the corners | <img src="https://github.com/lomination/ddnettools/assets/92266764/0402fa82-3cf7-4765-98a4-d6e184fcb5bb" width="100"> || None | <img src="https://github.com/lomination/ddnettools/assets/92266764/3c680942-7b04-469a-9271-31a9e464243c" width="60"> | `51+0` |
| Iterior | 1 | `i1` | `d1` (square) with one unfilled intern corner on the north-west corner | <img src="https://github.com/lomination/ddnettools/assets/92266764/36e3c70b-b40f-4b4f-b3fc-14ff50e3fd69" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/58d654f7-e253-4d4b-af8e-8fb455c1f1ec" width="60"> | `35+2` || None |
| Iterior | 2 | `i2` | `d1` (square) with two unfilled intern corners on the north-west and north-east corners | <img src="https://github.com/lomination/ddnettools/assets/92266764/6cbbaf97-0ea6-4e2a-9ba2-13eccb1db28b" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/4547c1b7-1e53-417f-ac3e-7f682fdc3aef" width="60"> | `85+2` || None |
| Iterior | 3 | `i3` | `d1` (square) with two unfilled intern corners on the north-west and south-east corners | <img src="https://github.com/lomination/ddnettools/assets/92266764/59c9409e-36e2-400a-8818-2ce617fe383e" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/1168d929-9496-474a-92f2-cb633a104ce5" width="60"> | `b0+1` || None |
| Iterior | 4 | `i4` | `d1` (square) with three unfilled intern corners on the north-west, north-east and south-east corners | <img src="https://github.com/lomination/ddnettools/assets/92266764/9a2fa270-e825-4232-b11d-a687629414c7" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/6ee55429-5136-4fbf-bcc5-83addd03a66e" width="60"> | `b1+3` || None |
| Iterior | 5 | `i5` | `d1` (square) with four unfilled intern corners on each of the corners | <img src="https://github.com/lomination/ddnettools/assets/92266764/25d49c93-c10e-425c-949b-10ae5d4b8e92" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/224f7ca7-4628-45d0-b17b-32e4e5a7618a" width="60"> | `b2+0` || None |
| Iterior | 6 | `i6` | `d2` (T) with one unfilled intern corner on the south-west corner | <img src="https://github.com/lomination/ddnettools/assets/92266764/69df4619-d106-4d91-82fd-ecdcb35dae9b" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/eadb7b6d-d03e-43fb-a8d9-bde6466fde81" width="60"> | `b3+1` || None |
| Iterior | 7 | `i7` | `d2` (T) with two unfilled intern corners on the south-west and south-east corners | <img src="https://github.com/lomination/ddnettools/assets/92266764/f9ce7159-fc86-4783-b503-f460cf1141c3" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/b72560e7-6ef5-484c-b948-7b4ea75b2d5e" width="60"> | `60+1` || None |
| Iterior | 8 | `i8` | `d4` (angle) with one unfilled intern corner on the south-east corner | <img src="https://github.com/lomination/ddnettools/assets/92266764/2ba8c0a9-54cc-4dcb-8031-34f32f318138" width="100"> | <img src="https://github.com/lomination/ddnettools/assets/92266764/3cb5cb6b-d268-4be6-adb4-a30743be9af2" width="60"> | `b4+0` || None |

As shown is the last columns, you can easily make grass (from grass_main_0.7) and freeze (from amazing_freeze) as follows:
```
[grass] // with grass_main_0.7 tileset

shadow
  with
    1+0 14+1 75+1 24+1 76+2 52+0 // default
    35+2 85+2 b0+1 b1+3 b2 b3+1 60+1 b4+0 // interior
  if 0 0 is full
  type -e+i
```
```
[freeze] // with amazing_freeze tileset

shadow
  with
    1+0 1+0 1+0 20+0 30+0 50+0 // default
    21+0 31+0 51+0 // exterior
  if 0 0 is full & 0 0 isnot 21+0 | 31+0 | 51+0
  type +e-i
```

#### Comment (command)

The [comment](https://github.com/lomination/ddnettools/wiki/Shadow) is considered as a command but is not structured in statements as other commands. The rules that the comment must follow are simple:
- rule 1: it must start at the beginning of a line
- rule 2: it must be inside a rule
- rule 3: it must not be inside another command
- rule 3: it must start with a hashtag character `#`

| Example | Validity | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|:-|:-:|:-:|:-:|:-:|:-:|
| <pre>[rule]<br># reset with basic tile<br>replace<br>  with 1<br>  if 0 0 is full</pre> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> |
| <pre>[rule]<br>replace # reset with basic tile<br>  with 1<br>  if 0 0 is full</pre> | <code><span style="color:red">No</span></code> | <code><span style="color:red">No</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> |
| <pre># reset with basic tile<br>[rule]<br>replace<br>  with 1<br>  if 0 0 is full</pre> | <code><span style="color:red">No</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:red">No</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> |
| <pre>[rule]<br>replace<br># reset with basic tile<br>  with 1<br>  if 0 0 is full</pre> | <code><span style="color:red">No</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:red">No</span></code> | <code><span style="color:green">Yes</span></code> |
| <pre>[rule]<br>  # reset with basic tile<br>replace<br>  with 1<br>  if 0 0 is full</pre> | <code><span style="color:red">No</span><code/> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:green">Yes</span></code> | <code><span style="color:red">No</span></code> |
