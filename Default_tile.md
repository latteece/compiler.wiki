The Powerrules [commands](Commands) involve most of the time a two-stage process requiring a default tile that will be used in intermediate processes. It should never appear at the end of the execution of a command.

It is crucial to ensure that the default tile is not used for any purpose other than this. By default, it is to `ff-3` (equivalent to `255 XFLIP ROTATE` in DDNet rules), as this tile is seldom used in tilesets. Always verify that the tileset does not use it. If it does, assign it to an empty slot in the tileset, before all of your rules.

To set it, use a colon character `:` followed by the desired [tile](Tile)between the [macros](Macro) adn the [commands](Commands) of your file.

For instance, you can assign it to index `a2` by simply writing:

```
:a2

[First rule]

...

[Second rule]

...
```
