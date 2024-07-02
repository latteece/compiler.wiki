> [!WARNING]
> There are two types of comment in the Powerrules language. One is a [command](#the-command) but the [other](#the-non-command) is not.

## The command

Although the comment is not structured in statements, it is condidered as a [command](Commands) because it is written in the output file when Powerrules are converted to DDNet rules.

The comment must follow a few rules to be valid (and not generate an error). They are as follows:
1. it must start at the beginning of a line
2. it must be inside a rule
3. it must not be inside another command
4. it must start with a hash character `#`

| Example                                                                                   |         1          |         2          |         3          |         4          |
| :---------------------------------------------------------------------------------------- | :----------------: | :----------------: | :----------------: | :----------------: |
| <pre>[rule]<br># reset with basic tile<br>replace<br>  with 1<br>  if 0 0 is full</pre>   | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes |
| <pre>[rule]<br>replace # reset with basic tile<br>  with 1<br>  if 0 0 is full</pre>      |  &#10060;&nbsp;No  | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes |
| <pre># reset with basic tile<br>[rule]<br>replace<br>  with 1<br>  if 0 0 is full</pre>   | &#128994;&nbsp;Yes |  &#10060;&nbsp;No  | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes |
| <pre>[rule]<br>replace<br># reset with basic tile<br>  with 1<br>  if 0 0 is full</pre>   | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes |  &#10060;&nbsp;No  | &#128994;&nbsp;Yes |
| <pre>[rule]<br>  # reset with basic tile<br>replace<br>  with 1<br>  if 0 0 is full</pre> | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes | &#128994;&nbsp;Yes |  &#10060;&nbsp;No  |

## The non command

The Powerrules language also has a comment. This comment should not be confused with the ["comment command"](#the-command). It will not be rendered in the generated DDNet rules file.

It is noted with a double slash `//` (and lasts until a new line character is found), or between `/*` and `*/` (and can include newline characters). This one can be used anywhere in the file. You can use it to describe what you are doing, give information about macros, commands...
