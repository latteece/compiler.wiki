The comment is considered as a command, but is not structured in statements like other commands.

## Warning

There are 2 types of comments:
- The first one is noted with a double slash `//` (and lasts until a new line character is found) or between `/*` and `*/` (and can include new line characters). This one can be used anywhere in the file and won't appear in the generated file. You can use it to describe what you are doing, give information about tiles...
- The second one is marked with a hashtag `#` as in the DDNet rules language. This one will be written in the generated file. Note that it is considered as a [command](https://github.com/lomination/ddnettools/wiki/Command), so it must be inside a rule and must be at the **beginning of a line**.

## Rules

The rules that the comment must follow are simple:
- rule 1: it must start at the beginning of a line
- rule 2: it must be inside a rule
- rule 3: it must not be inside another command
- rule 4: it must start with a hash character `#`

| Example | Validity | Rule 1 | Rule 2 | Rule 3 | Rule 4 |
|:-|:-:|:-:|:-:|:-:|:-:|
| <pre>[rule]<br># reset with basic tile<br>replace<br>  with 1<br>  if 0 0 is full</pre> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> |
| <pre>[rule]<br>replace # reset with basic tile<br>  with 1<br>  if 0 0 is full</pre> | <span style="color:red">No</span> | <span style="color:red">No</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> |
| <pre># reset with basic tile<br>[rule]<br>replace<br>  with 1<br>  if 0 0 is full</pre> | <span style="color:red">No</span> | <span style="color:green">Yes</span> | <span style="color:red">No</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> |
| <pre>[rule]<br>replace<br># reset with basic tile<br>  with 1<br>  if 0 0 is full</pre> | <span style="color:red">No</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:red">No</span> | <span style="color:green">Yes</span> |
| <pre>[rule]<br>  # reset with basic tile<br>replace<br>  with 1<br>  if 0 0 is full</pre> | <span style="color:red">No</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:green">Yes</span> | <span style="color:red">No</span> |

