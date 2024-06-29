A temporary tile is a [tile](Tile) without [direction](Tile#direction). So it is only an [index](Tile#index).

The Powerrules [commands](Commands) involve most of the time a two-stage process requiring a temporary tile that will be used in intermediate processes. It should never appear at the end of the execution of a command.

It is crucial to ensure that the default tile is not used for any purpose other than this. By default, it is to `ff` (equivalent to `255` in DDNet rules), as this tile is seldom used in tilesets. Always verify that the tileset does not use it. If it does, assign it to an empty slot in the tileset, before all of your rules.

To set it, use a colon character `:` followed by the desired [tile](Tile) between the [macros](Macro) and the [commands](Commands) of your file.

For instance, you can assign it to index `a2` by simply writing:

```
def macro = ...

:a2

[First rule]

...

[Second rule]

...
```
