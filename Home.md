The Powerrules language is translatable into the DDNet rules language. It aims to make rules easier to write and more powerful, especially with macros and specific commands.

You can find some tutorials on the [tutorial page](https://github.com/lomination/ddnettools/wiki/Tutorial)

## Overall structure

The newrules format can be divided into 2 parts:
- the macro definition (optional)
- the definition of the rules

You cannot change this order, you have to: define all your macros before writing your rules.

## Grammar

Here are two tables describing the grammar of the Powerrules language. It only describes the "interesting" parts of the language, i.e. parts that are not just syntax and that have an influence on the generated result. As in [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression):
- `?` symbol means that the preceding token is optional
- `*` symbol means that the preceding token can be repeated 0 or more times
- `+` symbol means that the preceding token can be repeated 1 or more times
- `|` symbol means the logical operator `or` (exclusive, so equivalent to `xor`)

| Composite object name | Composition |
|:-|:-|
| `newrules file` | `macro definition`* `tile`? `rule`+ |
| `macro definition` | `macro name` `macro parameters` `macro content` |
| `rule` | `rule name` `command`* |
| `command` | `replace` \| `shadow` \| `comment` |
| `replace` | `tile` `condition`* `random chance`? `direction`* |
| `shadow` | `tile`+ `condition`* `shadow type` |
| `comment` | `comment content` |
| `condition` | `position` `matcher` |
| `matcher` | `full matcher` \| `empty matcher` \| `generic matcher` |
| `generic matcher` | `operator` `tile matcher` |
| `tile matcher` | `index` `direction` \| `any direction` |
| `tile` | `index` `direction` |

| Single object name | Regex (Java) | Description | Example | Dedicated documentation |
|:-|:-|:-|:-|:-|
| `macro name` | `\w+` | A non-empty sequence of word characters, may contain digits and underscores `_` | `reset_with_index_0` | [Macro](https://github.com/lomination/ddnettools/wiki/Macro) |
| `macro parameters` | `[ \w,]*` | A sequence of word characters and commas `,`, may contain digits and underscores `_` | `tile 1,tile 2` | [Macro](https://github.com/lomination/ddnettools/wiki/Macro) |
| `macro content` | `[^\"]+` | A non-blank sequence of characters other than double quotation marks `"` | `# add a comment` | [Macro](https://github.com/lomination/ddnettools/wiki/Macro) |
| `rule name` | `[^\n]+` | A non-blank sequence of characters other than carriage returns, often written as `\n` | `Draw some grass :)` |
| `comment content` | `#[^\n]*` |  A hashtag character `#` followed by a sequence of characters other than carriage return, often written as `\n` | `# Here is a little comment` | [Comment](https://github.com/lomination/ddnettools/wiki/Comment) |
| `index` | `[a-f0-9]{1,2}` | One or two characters from `a` to `f` or from `0` to `9` (equivalent to a 2-digit [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) number) | `b` | [Tile](https://github.com/lomination/ddnettools/wiki/Tile) |
| `dir` | `[+-][0-3]` | A plus sign (`+`) or a minus sign (`-`) followed by a number from `0` to `3` | `+2` | [Direction](https://github.com/lomination/ddnettools/wiki/Direction) |
| `random chance` | `\d+(?:\.\d+)?%?` | One or more digits from `0` to `9`, possibly followed by a dot `.` and one or more digits from `0` to `9`, possibly followed by a percentage sign `%` | `12.2%` | [Random statement](https://github.com/lomination/ddnettools/wiki/Command#random-statement) |
| `shadow type` | `[+-]e[+-]i` | The characters `e` and `i`, preceded by either the plus sign (`+`) or the minus sign (`-`) | `+e-i` | [Type statement](https://github.com/lomination/ddnettools/wiki/Command#type-statement) |
| `position` | `-?\d+ +-?\d+` | Eventually a minus sign `-` followed by one or more digits from `0` to `9`, twice and separated by one or more spaces ` ` | `-1 0` | [Position](https://github.com/lomination/ddnettools/wiki/Condition#position) |
| `full matcher` | `is +full\|full\|is +empty` | Either the word `full`, or the words `is` and `full` seperated by one or more spaces, or the words `isnot` and `empty` seperated by one or more spaces | `isnot   empty` | [Matcher](https://github.com/lomination/ddnettools/wiki/Condition#matcher) |
| `empty matcher` | `is +empty\|empty\|is +full` | Either the word `empty`, or the words `is` and `empty` seperated by one or more spaces, or the words `isnot` and `full` seperated by one or more spaces | `is  empty` | [Matcher](https://github.com/lomination/ddnettools/wiki/Condition#matcher) |
| `operator` | `is\|isnot` | Either the word `is` or the word `isnot` | `is` | [Operator](https://github.com/lomination/ddnettools/wiki/Condition#operator) |
| `any direction` | `\*` | The asterisk character (`*`) | `*` | [Any direction](https://github.com/lomination/ddnettools/wiki/Tile#tile-matcher-case) |

You can have a look at the [rule parser](https://github.com/lomination/ddnettools/blob/main/shared/src/main/scala/lomination/ddnettools/parser/RuleFileParser.scala) if you want more details (you don't need to know Scala, but you do need to know Regex).
