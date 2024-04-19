The [comment](https://github.com/lomination/ddnettools/wiki/Shadow) is considered as a command but is not structured in statements as other commands.

## Warning

- There are 2 types of comments:
  - The first one is noted with a double slash `//` (and lasts until a new line character is found) or between `/*` and `*/` (and can include new line characters). This one can be used anywhere in the file and won't appear in the generated file. You can use it to describe what you do, give information about tiles...
  - The second one is noted with a hashtag `#` as in DDNet rules language. This one will be written in the generated file. Be aware that it is considered as a [command](https://github.com/lomination/ddnettools/wiki/Home#remarks), so it must be inside a rule and must be at the **beginning of a line**.

## Rules

The rules that the comment must follow are simple:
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

