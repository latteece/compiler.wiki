*Work in progress*

## Intro

In this tutorial, we are going to look at all the features that the Powerrules language provides and how they can help us to write rules faster and easier. For instance, using the tileset `grass_main_0.7.png` (among the default tilesets included in the game files) which looks like this:

<img src="https://github.com/lomination/Powerrules/assets/92266764/89f25b4c-51d8-4e18-997f-4d204391351e" width=600>

You can, thanks to rules, automaticaly change this:

<img src="https://github.com/lomination/Powerrules/assets/92266764/3df43108-cd8e-45e1-a8e9-69359b9a97ea" width=600>

Into this:

<img src="https://github.com/lomination/Powerrules/assets/92266764/59b452ff-d511-469e-96c8-aa53b9dead66" width=600>

## Example

We will now try to make an autorule file for the tileset `grass_main_0.7.png` (by default included in the DDNet client) which looks like this:

![grass_main_0.7.png](https://github.com/lomination/Powerrules/assets/92266764/89f25b4c-51d8-4e18-997f-4d204391351e)

This annoted version will help us to see better the various tiles of this tileset. You can also take a screenshot while displaying the tileset you are using in the DDNet client's editor with info enabled in hex mode (Settings > Info > Hex).

![annotated_grass_main 0 7](https://github.com/lomination/Powerrules/assets/92266764/6204d9a5-9406-441c-9aaf-743fa513aa1e)

First, we might want to make different rules such as:
- [`Dirt`](#dirt) that will place ground on every border and random bones inside
- [`Default`](#default) that will add in addition some grass on top
- [`Grass`](#grass) that will put grass on every border and random bones inside
- [`Cave`](#cave) that will use the darker tile on the right of the tileset
- [`Dark cave`](#dark-cave): bonus

### Dirt

First, we can start by replace every full tile by the default `1+0` using the replace command. To do so:

```
replace with 1 if 0 0 is full
```

As we will use it at the beginning of every rule, we can create a macro that will make the rules clearer:

```
def reset = "replace with 1 if 0 0 is full"
```

Then, we can place the dirt, using a shadow command. 

```
shadow
  with
    1 14+1 24+1 75+1 76+2 52 // basic tiles
    35+2 85+2 b0+1 b1+3 b2 b3+1 60+1 b4 // internal corners
  if 0 0 is 1+0
  type -e+i
```

Then, can to add some ornaments that the tileset provides, such as small bones into the ground (indexes `42`, `43`, `44` and `53`). To do that, we can use the [replace command](Replace), with a [random statement](Commands#random-statement). As we will use it multiple times in different, we can define a macro to do this, that we will write **at the beginning of the file**.

```
def small_bones =
"replace
  with 42
  if 0 0 is 1+0
  random 250
replace
  with 43
  if 0 0 is 1+0
  random 250
replace
  with 44
  if 0 0 is 1+0
  random 250
replace
  with 53
  if 0 0 is 1+0
  random 250"
```

We can write a similar macro to place 2x2 bones (indexes `40`, `41`, `50`, `51` and `45`, `46`, `55`, `56`), using the shape command.

```
def big_bones =
"shape
  apply
    1 2
    3 4
  on
    f f
    f f
  using
    1 -> 40
    2 -> 41
    3 -> 50
    4 -> 51
    f -> is 1+0
  neutral 1+0
  random 500
shape
  apply
    1 2
    3 4
  on
    f f
    f f
  using
    1 -> 45
    2 -> 46
    3 -> 55
    4 -> 56
    f -> is 1+0
  neutral 1+0
  random 500"
```

This is it! Our rule is finished. Here is the final result:

```
def reset = "replace with 1 if 0 0 is full"

def small_bones =
"replace
  with 42
  if 0 0 is 1+0
  random 250
replace
  with 43
  if 0 0 is 1+0
  random 250
replace
  with 44
  if 0 0 is 1+0
  random 250
replace
  with 53
  if 0 0 is 1+0
  random 250"

def big_bones =
"shape
  apply
    1 2
    3 4
  on
    f f
    f f
  using
    1 -> 40
    2 -> 41
    3 -> 50
    4 -> 51
    f -> is 1+0
  neutral 1+0
  random 500
shape
  apply
    1 2
    3 4
  on
    f f
    f f
  using
    1 -> 45
    2 -> 46
    3 -> 55
    4 -> 56
    f -> is 1+0
  neutral 1+0
  random 500"

[Dirt]

$reset

shadow
  with
    1 14+1 24+1 75+1 76+2 52 // basic tiles
    35+2 85+2 b0+1 b1+3 b2 b3+1 60+1 b4 // internal corners
  if 0 0 is 1+0
  type -e+i

$small_bones

$big_bones
```

### Default

As in the preceding rule, we can start by invoking the macro `reset`, and use the same shadow command.

```
$reset

shadow
  with
    1 14+1 24+1 75+1 76+2 52 // basic tiles
    35+2 85+2 b0+1 b1+3 b2 b3+1 60+1 b4 // internal corners
  if 0 0 is 1+0
  type -e+i
```

Then we can add the desired grass on top the the result. To do so, we can use the replace command to:

| Replaced                                            | Replacing                       | Directions |
| :-------------------------------------------------- | :------------------------------ | :--------: |
| dirt upper border (`14+1`)                          | grass upper border (`10+0`)     |    `+0`    |
| two dirt corners in a row (`24+1` on top of `35+2`) | grass (`20+0` on top of `30+0`) | `+0` `-0`  |
| the rest of the corners (`24+1`)                    | demi grass corners (`4+0`)      | `+0` `+1`  |