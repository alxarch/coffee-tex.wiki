## Mathlists

When in math mode `TeX` first makes a list of [Atoms](#Atoms) then convert it to an [Hlist](Horizontal-Mode#hlist) in a second pass.


## Atoms

[Mathlists](#Mathlists) are composed of atoms.

Each atom has 3 fields called *nucleus*, *superscript*, *subscript*.


### ACC

From `\mathaccent`

### BIN
### CLOSE
### INNER
### OP

Atoms like `\sum` or `\int`.

`\limits`, `\nolimits` affect this atom

### OPEN
### ORD
### OVER

From `\overline`

### PUNCT
### RAD

From `\radical`

`\sqrt`
`\root (math) \of (math)`

### REL
### UNDER

From `\underline`

### VCENT

From `\vcenter`

### Callback

This is a type to use to handle "special" atoms like `\mathchoice` or style changes (`\scriptstyle`).
The atom's nucleus will be a callback function that takes a `scope` argument and returns an [hbox](Horizontal-mode#hbox) or `null`.

## Styles

`C` stands for current style
`C'` stands for current style's "cramped" version

`D` > `D'` > `T` > `T'` > `S` > `S'` > `SS` > `SS'`

Style atoms in the middle of the list do not affect style of right boundary.

### `D` and `D'` Display

### `T` and `T'` Text

### `S` and `S'` Script

### `SS` and `SS'` Scriptscript


## Other



## Superscripts and subscripts

### `δ`

The amount of horizontal displacement between subscript and superscript

### `u`

Amount by which superscript will be shifted up.


### `v`

Amount by which subscript will be shifted down.

## Font metrics


### Symbol font metrics

> σ<sub>1-22</sub>

Symbol fonts (family 2)

#### σ<sub>5</sub>

Font's `x_height`

#### σ<sub>17</sub>

Maximum amount of subscript down shift.


#### σ<sub>2</sub>

`delimiter 1` Rule 15.e

Minimum height of delimiters in styles `D` and `D'`.


#### σ<sub>21</sub>

`delimiter 2` Rule 15.e

Minimum height of delimiters in styles `T`, `T'`, `S`, `S'`, `SS`, `SS'`.

#### σ<sub>22</sub>

Axis height

### Extension font metrics

> ξ<sub>1-13</sub>

Extension fonts (family 3)

#### ξ<sub>8</sub>

Default rule thickness


