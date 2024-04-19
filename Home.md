The Powerrules language is transpilable into DDNet rules language. It aims to make the rules easier to write and more powerful in particular thanks to macros and specific commands.

You can find some tutorials on the [tutorial page](https://github.com/lomination/ddnettools/wiki/Tutorial)

## Overall structure

The newrules format can be splited into 2 parts:
- definition of the macros (optional)
- definition of the rules
This order cannot be changed, you must: (eventually) define your macros, then write and define your rules.

## Grammar

Here are two tables that aim to descibe the grammar of the Powerrules language. It describes only the "interesting" parts of the language, meaning parts that are not simply syntax and that will have an influence on the generated result. As in [regular expressions](https://en.wikipedia.org/wiki/Regular_expression),
- `?` symbol means that the preceding token is optional
- `*` symbol means that the preceding token can be repeted 0 or more times
- `+` symbol means that the preceding token can be repeted 1 or more times
- `|` symbol means logical operator `or` (exclusive, so correspond to `xor`)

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
| `macro name` | `\w+` | A non-empty sequence of word characters, can contain digits and underscores `_` | `reset_with_index_0` | [Macro](https://github.com/lomination/ddnettools/wiki/Macro) |
| `macro parameters` | `[ \w,]*` | A sequence of word characters and commas `,`, can contain digits and underscores `_` | `tile 1,tile 2` | [Macro](https://github.com/lomination/ddnettools/wiki/Macro) |
| `macro content` | `[^\"]+` | A non-empty sequence of characters except double quote `"` | `# add a comment` | [Macro](https://github.com/lomination/ddnettools/wiki/Macro) |
| `rule name` | `[^\n]+` | A non-empty sequence of characters except carriage return often noted `\n` | `Draw some grass :)` |
| `comment content` | `#[^\n]*` |  A hashtag character `#` followed by a sequence of characters except carriage return often noted `\n` | `# Here is a little comment` | [Comment](https://github.com/lomination/ddnettools/wiki/Comment) |
| `index` | `[a-f0-9]{1,2}` | One or two characters from `a` to `f` or from `0` to `9` (correspond to a 2 digit [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) number) | `b` | [Tile](https://github.com/lomination/ddnettools/wiki/Tile) |
| `dir` | `[+-][0-3]` | A plus `+` or a minus `-` character followed by a digit from `0` to `3` | `+2` | [Direction](https://github.com/lomination/ddnettools/wiki/Direction) |
| `random chance` | `\d+(?:\.\d+)?%?` | One or more digits from `0` to `9`, eventually followed by a dot `.` and one or more digits from `0` to `9`, and enventually followed by a percent character `%` | `12.2%` | [Random statement](https://github.com/lomination/ddnettools/wiki/Command#random-statement) |
| `shadow type` | `[+-]e[+-]i[+-]s` | Characters `e`, `i` and `s`, each one preceded by either a plus character `+` or a minus character `-` | `+e-i-s` | [Type statement](https://github.com/lomination/ddnettools/wiki/Command#type-statement) |
| `position` | `-?\d+ +-?\d+` | Eventually a minus character `-` followed by one or more digits from `0` to `9`, twice and seperated by one or more space characters ` ` | `-1 0` | [Position](https://github.com/lomination/ddnettools/wiki/Condition#position) |
| `full matcher` | `is +full\|full\|is +empty` | Either the word `full`, or the words `is` and `full` seperated by one or more space characters, or the words `isnot` and `empty` seperated by one or more space characters | `isnot   empty` | [Matcher](https://github.com/lomination/ddnettools/wiki/Condition#matcher) |
| `empty matcher` | `is +empty\|empty\|is +full` | Match either the word `empty`, or the words `is` and `empty` seperated by one or more space characters, or the words `isnot` and `full` seperated by one or more space characters | `is  empty` | [Matcher](https://github.com/lomination/ddnettools/wiki/Condition#matcher) |
| `operator` | `is\|isnot` | Either the word `is` or the word `isnot` | `is` | [Operator](https://github.com/lomination/ddnettools/wiki/Condition#operator) |
| `any direction` | `\*` | The asterisk character | `*` | [Any direction](https://github.com/lomination/ddnettools/wiki/Tile#tile-matcher-case) |

You can take a look at the [rule parser](https://github.com/lomination/ddnettools/blob/main/shared/src/main/scala/lomination/ddnettools/parser/RuleFileParser.scala) if you want more details (you don't have to know scala but regex).
