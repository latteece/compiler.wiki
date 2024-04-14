
The newrules language is transpilable in DDNet rules language. It makes the rules easier to write and more powerful in particular thanks to macros and specific commands.

A file in the newrules format follows this grammar:
- `newrulefile` -> `macro`* (":" `tile`)? `rule`+
- `macro` -> [documentation](https://github.com/lomination/ddnettools/wiki/Macros)
- `tile` -> [documentation](https://github.com/lomination/ddnettools/wiki/Objects#?)
- `rule` -> `title` `command`*
- `title` ->"[" *`rule` `name`* "]"
- `command` -> `replace` | `shadow` | `comment`
- `replace` -> [documentation](https://github.com/lomination/ddnettools/wiki/Replace)
- `shadow` -> [documentation](https://github.com/lomination/ddnettools/wiki/Shadow)
- `comment` -> [documentation](https://github.com/lomination/ddnettools/wiki/Comment)

The newrules format can be splited in 3 parts:
- definition of the macros
- specification of the default tile
- definition of the rules
This order cannot be changed! You must define you macro, then eventually specify your default tile and finally write your rules.

There are 2 types of comments.
- The first one is ignored when the code is transpilled. It is noted with a double slash `//` (lasts until a new line character is found) or between `/*` and `*/` (can include new line characters). This one can be used everywhere in the file.
- The second one is not ignored and will be written in the output. It is considered as a [command](link_to_commands) meaning that it has to be inside a rule and has to be at the **beginning of a line**. This one is noted with a hashtag `#` as in DDNet rules language.

Here are some differences you need to know about:
- tiles are written using [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal)
- description of tile direction is different. See [this](https://github.com/lomination/ddnettools/wiki/Dir) to learn about it.
