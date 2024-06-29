The comment is considered as a command, but is not structured in statements like other commands.

The comment must follow a few rules to be valid (and not generate an error). They are as follows:
- rule 1: it must start at the beginning of a line
- rule 2: it must be inside a rule
- rule 3: it must not be inside another command
- rule 4: it must start with a hash character `#`

| Example                                                                                   |                Rule 1                |                Rule 2                |                Rule 3                |                Rule 4                |
| :---------------------------------------------------------------------------------------- | :----------------------------------: | :----------------------------------: | :----------------------------------: | :----------------------------------: |
| <pre>[rule]<br># reset with basic tile<br>replace<br>  with 1<br>  if 0 0 is full</pre>   | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> |
| <pre>[rule]<br>replace # reset with basic tile<br>  with 1<br>  if 0 0 is full</pre>      |  &#10060; <span style="color:red">No</span>   | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> |
| <pre># reset with basic tile<br>[rule]<br>replace<br>  with 1<br>  if 0 0 is full</pre>   | &#128994; <span style="color:green">Yes</span> |  &#10060; <span style="color:red">No</span>   | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> |
| <pre>[rule]<br>replace<br># reset with basic tile<br>  with 1<br>  if 0 0 is full</pre>   | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> |  &#10060; <span style="color:red">No</span>   | &#128994; <span style="color:green">Yes</span> |
| <pre>[rule]<br>  # reset with basic tile<br>replace<br>  with 1<br>  if 0 0 is full</pre> | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> | &#128994; <span style="color:green">Yes</span> |  &#10060; <span style="color:red">No</span>   |

## Warning

The Powerrules language also has a comment. This comment should not be confused with the "comment command". It will not be rendered in the generated DDNet rules files.

It is noted with a double slash `//` (and lasts until a new line character is found), or between `/*` and `*/` (and can include newline characters). This one can be used anywhere in the file. You can use it to describe what you are doing, give information about macros, commands...
