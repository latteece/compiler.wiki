# Tutorial for users with DDNet rules experience


The newrules language is transpilable in DDNet rules langugage. It makes the rules easier to write and more powerful in particular thanks to macros and specific commands.

A file in the newrules format follows this grammar:
`newrulefile` -> `macro`* (":" `tile`)? `rule`+
`macro` -> [documentation](https://github.com/lomination/ddnettools/wiki/Macros)
`tile` -> [documentation](https://github.com/lomination/ddnettools/wiki/Objects#?)
`rule` -> `title` `command`*
`title` -> "[" *rule name* "]"
`command` -> replace | shadow | comment
`replace` -> [documentation](https://github.com/lomination/ddnettools/wiki/Replace)
`shadow` -> [documentation](https://github.com/lomination/ddnettools/wiki/Shadow)
`comment` -> [documentation](https://github.com/lomination/ddnettools/wiki/Comment)

The newrules format can be splited in 3 parts:
- definition of the macros
- specification of the default tile
- definition of the rules
This order cannot be changed! You must define you macro, then eventually specify your default tile and finally write your rules.

Before starting, here are some remarks:

- There are 2 types of comments.
  - The first one is ignored when the code is transpilled. It is noted with a double slash `//` (lasts until a new line character is found) or between `/*` and `*/` (can include new line characters). This one can be used everywhere in the file.
  - The second one is not ignored and will be written in the output. It is considered as a [command](link_to_commands) meaning that it has to be inside a rule and has to be at the **beginning of a line**. This one is noted with a hashtag `#` as in DDNet rules language.
- tiles are written using [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal)
- description of tile direction is different. See [this](https://github.com/lomination/ddnettools/wiki/Dir) to learn about it.

## Macros

This new language introduce macros. You can learn more about their usage in details [here](https://github.com/lomination/ddnettools/wiki/Macros).

## Default tile

The default tile is used for intermediate process and will not appear at the end of the execution of the command and therefore of the rule.

To set it, use colon followed by the desired tile. For example, you can set it to index a2 using:
```
:a2
```
It is set by default to ff-3. Please ensure that the tile is not used anywhere to avoid commands to change tiles that souldn't change.

## Rules

Rules work the same way that in DDNet rules. You have to give them a name using brackets `[` and `]`. Then, you can add [commands]().

For example:
```
[My new rule]

replace with 1
# put index 1 everywhere
```

### Replace command

The replace command is similar to the "index statement" in DDNet rules. It replace every tile  satisfaying a condition by a new tile. It is called by using `replace` key word or `re` followed by the desired parameters. Parameters are:
- [with statement]() (required): the tile you want to put
- [if statement]() (optional): the conditions that the tile must satisfy to be replaced. **It has no default rule** meaning that without set condition, this command will filla all your tile layer with the given tile. You will often use `0 0 is full` as condition to avoid this
- [random statement]() (optional): the chance of the tile to be remplaced
- [rotate statement]() (optional): ...

For example:
```
replace
  with 1
  if 0 0 is full & 0 0 isnot 12* | 13* | 14*
```
Will result in:
```
Index 1
Pos 0 0 FULL
Pos 0 0 NOTINDEX 12 OR 13 OR 14
```
Here, a `NoDefaultRule` and a `NewRun` will be generated at the second and the last line but they can be ignored in this example.

### Shadow command


### Comment (command)

The comment is considered as a command. Therefore it has to be at the beginning of a line.

Here is an example of valid comment:
```
# reset with basic tile
replace
  with 1
  if 0 0 is full
```
Here is an example of not valid comment:
```
replace # reset with basic tile
  with 1
  if 0 0 is full
```



