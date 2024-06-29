The Powerrules language is translatable into the DDNet rules language. It aims to make rules easier to write and more powerful, especially thanks to macros and specific commands.

You can find some tutorials on the [tutorial page](Tutorial)

## Overall structure

A Powerules file can be divided into 2 parts:
- the [macro](Macro) definition (optional)
- the definition of the [rules](Rule)

You cannot change this order, i. e. you have to define all your macros before writing any of your rules.

## Grammar

Here are two tables describing the grammar of the Powerrules language. It only describes the "interesting" parts of the language, i.e. parts that are not just syntax and that have an influence on the generated result. *Almost* as in [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression):
- `?` symbol means that the preceding token is optional
- `*` symbol means that the preceding token can be repeated 0 or more times
- `+` symbol means that the preceding token can be repeated 1 or more times
- `|` symbol means the logical exclusive operator `or` (equivalent to `xor`)
- `[]` symbols mean that the contained tokens are not forced to be in order

#### General

| Composite object  | Composition                                                                                         |
| :---------------- | :-------------------------------------------------------------------------------------------------- |
| Powerules_file    | macro* default_tile? rule+                                                                          |
| macro             | macro_name macro_parameter* macro_content                                                           |
| rule              | rule_name command*                                                                                  |
| command           | replace \| shadow \| shape \| comment                                                               |
| replace           | [with_statement if_statement? random_statement? rotate_statement?]                                  |
| shadow            | [with_statement if_statement? type_statement?]                                                      |
| shape             | [apply_statement on_statement using_statement neutral_statement random_statement rotate_statement?] |
| with_statement    | tile+                                                                                               |
| if_statement      | condition+                                                                                          |
| random_statement  | random_chance                                                                                       |
| rotate_statement  | direction+                                                                                          |
| type_statement    | shadow_type                                                                                         |
| apply_statement   | pattern                                                                                             |
| on_statement      | pattern                                                                                             |
| using_statement   | dictionary                                                                                          |
| neutral_statement | tile                                                                                                |
| condition         | position operator matcher                                                                           |
| matcher           | full_matcher \| edge_matcher \| generic_matcher                                                     |
| generic_matcher   | tile_matcher+                                                                                       |
| tile_matcher      | (numeric_index \| outside_index) (direction \| any_direction)                                       |
| tile              | numeric_index direction                                                                             |

#### Single objects

| Name                                              | Regex (Java)      | Description                                                                                                                                            | Meaning                                                                                                          | Example                      |
| :------------------------------------------------ | :---------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- | :--------------------------- |
| [macro_name](Macro)                               | `\w+`             | A non-empty sequence of word characters, may contain digits and underscores `_`                                                                        | The name used to invoke the macro                                                                                | `reset_with_index_0`         |
| [macro_parameters](Macro)                         | `[ \w,]*`         | A sequence of word characters and commas `,`, may contain digits and underscores `_`                                                                   | The names of the parameters of the macro that indicate their role                                                | `tile 1, tile 2`             |
| [macro_content](Macro)                            | `[^\"]+`          | A non-blank sequence of characters other than double quotation marks `"`                                                                               | The text that will replace the macro call                                                                        | `re with 1+0 if 0 0 is full` |
| rule_name                                         | `[^\n]+`          | A non-blank sequence of characters other than carriage returns, often written as `\n`                                                                  | The name of the rule that describes its generated result                                                         | `Grass`                      |
| [comment](Comment)                                | `#[^\n]*`         | A hashtag character `#` followed by a sequence of characters other than carriage return, often written as `\n`                                         | The content of the comment, used to clarify the rules                                                            | `Here is a comment`          |
| [random_chance](Commands#random-statement)        | `\d+(?:\.\d+)?%?` | One or more digits from `0` to `9`, possibly followed by a dot `.` and one or more digits from `0` to `9`, possibly followed by a percentage sign `%`  | The chance a command has to be executed on each tile of the tileset                                              | `12.2%`, `0.5`               |
| [shadow_type](Commands#type-statement)             | `[+-]e[+-]i`      | The characters `e` and `i`, preceded by either the plus sign (`+`) or the minus sign (`-`)                                                             | The type of shape drawn. Determines whether external and internal corners must be placed or not                  | `+e-i`                       |
| [position](Condition#position)                    | `-?\d+ +-?\d+`    | Eventually a minus sign `-` followed by one or more digits from `0` to `9`, twice and separated by one or more spaces ` `                              | The relative position from the current tile under the form `x y` with x from left to right and y from up to down | `-1 0`, `1 -3`               |
| [operator](Condition#operator)                    | `is\|isnot`       | Either the word `is` or the word `isnot`                                                                                                               | Determines whether the condition must or not be met for the command to be executed                               | `is`                         |
| [full_matcher](Condition#full-and-empty-matchers) | `full\|empty`     | Either the word `full`, or the words `is` and `full` seperated by one or more spaces, or the words `isnot` and `empty` seperated by one or more spaces | Determines whether the specified position must or not be full                                                    | `empty`                      |
| [edge_matcher](Condition#edge-matcher)            | `edge`            | The word `edge`                                                                                                                                        | Ensure the current position is not on the edge of the layer                                                      | `edge`                       |
| [numeric_index](Tile#index)                       | `[a-f0-9]{1,2}`   | One or two characters from `a` to `f` or from `0` to `9` (equivalent to a 2-digit [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) number)     | The index of a tile or tilematcher                                                                               | `b`                          |
| [outside_index](Condition#generic-matcher)        | `-1\|outside`     | Either the number minus one `-1` or the word `outside`                                                                                                 | The index that can be used or tile matchers                                                                      | `outside`                    |
| [direction](Tile#direction)                       | `[+-][0-3]`       | A plus sign (`+`) or a minus sign (`-`) followed by a number from `0` to `3`                                                                           | The direction of a tile or tilematcher                                                                           | `+2`                         |
| [any_direction](Condition#generic-matcher)        | `\*`              | The asterisk character (`*`)                                                                                                                           | The direction that can be used for tile matchers                                                                 | `*`                          |

You can have a look at the [rule parser](https://github.com/lomination/Powerrules/blob/main/shared/src/main/scala/lomination/Powerrules/parser/RuleFileParser.scala) if you want more details (you do need to know Scala and regular expressions).
