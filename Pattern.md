A pattern is a rectangular grid of single non-whitespace characters that describe the current state of the selected layer. It is used in the [shape command](Shape) in the [`apply`](Commands#apply-statement) and [`on`](Commands#on-statement) statements. It allows you to describe either what tile to place in a certain position, or what tile there must be in a certain position for it to be replaced.

It needs a [dictionary](Dictionary) provided through an [`using` statement](Commands#using-statement) that associates a tile (or a tile matcher) with each character of the pattern.

## Syntax

A pattern must be rectangular. Its length (x-size) is defined by the lenght of the first line and its width (y-size) is define by the number of lines. If another line has more elements, the surplus might not be taken into consideration. If another line has less elements, it might generate an error.

All Unicode characters are allowed.

> [!NOTE]
> In a pattern, only non-whitespace characters are considered. Spaces can optionally being used between the characters for a better rendering. For instance, these are valid patterns that are equal:
> 
> ```
> T #
> # T
> R R
> ```
> 
> ```
> T#
> #T
> RR
> ```
> 
> ```
> T     #
> #  T
> R              R
> ```
> 
> *The first code is the recommended way to write patterns because it is the clearest one.*
