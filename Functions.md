# Catalog of NewStack Functions
***
Here you'll find every NewStack function and their symbol, etymology, input, and meaning.
***
## Constants
Symbol|Name|Value|Etymology
------|----|-----|---------
`j`|Imaginary unit|*i*|Common Computational *i*
`π`|Pi|3.14159...|Symbol for pi
`τ`|Tau|6.28318...|Symbol for tau
`η`|Eta|1.57079...|Common for half pi
`∞`|Infinity|100000...|Infinity symbol
`ε`|Epsilon|0.00000...1|Symbol for infinitesimal
`½`|One half|0.5|Fraction
`e`|euler's constant|2.71828...|Symbol for e
`½`|One half|0.5|Fraction
`φ`|Golden ratio or phi|1.61803...|Symbol for phi
`L`|Stack length|Current length of stack|L as in Length
`ᵢ`|Input|User's input|i as in input
`x`|variable|Current variable|Common variable symbol
***
## Basic functions

Symbol|Function|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`[`|Append|`]`|`[a] or [a,b,c,...]`|`[1,45,π]`|Array-like|Add number or list to stack
`Đ`|Delete|`none`|`none`|`Đ`|D as in Delete|Clear the current stack
`Σ`|Summation|`none`|`none`|`Σ`|Sum symbol|Sums the stack into one element
`∏`|Product|`none`|`none`|`∏`|Product symbol|Multiplies entire stack
`→`|Shift right|` `|`none` or `→a`|`→7 `|Directional|Shifts stack right `a` times
`←`|Shift left|` `|`none` or `←a`|`←7 `|Directional|Shifts stack left `a` times
`p`|Pop bottom|` `|`none` or `pa`|`q2 `|p as in pop|Pops bottom elements
`q`|Pop top|` `|`none` or `qa`|`q2 `|Mirror of p|Pops top elements
`ᴙ`|Reverse|`none`|`none`|`ᴙ`|Reverse r as in reverse|Reverses stack
`$`|Sort|`none`|`none`|`$`|S as in Sort|Sorts stack numerically
`O`|Operation|` `|`O~formula~`|`O2x+2 `|O as in operation|Performs operation on entire stack
`ᵴ`|Swap|` `|`ᵴa,b`or`ᵴa,b,c,...`|`ᵴ0,8 `|s as in swap|Swaps element `a` with element `b`

***

## Ranges and sets

### Ranges

Symbol|Function|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`N`|Exclusive natural range|` `|`Na`|`N100`|Natural set symbol|Appends the natural numbers 1 to `a`
`Ṇ`|Inclusive natural range|` `|`Ṇa`|`Ṇ100`|Natural set symbol|Appends the natural numbers 0 to `a`
`Z`|Integer range|` `|`Za,b`|`Z3,9`|Integer set symbol|Appends the integers `a` to `b`
`R`|Exclusive range|` `|`Ra,b,c`|`R0,1,0.1`|R as in Range|Appends the numbers `a` to `b-c` with step `c`
`Ṛ`|Inclusive range|` `|`Ra,b,c`|`R0,1,0.1`|R as in Range|Appends the numbers `a` to `b` with step `c`
`r`|Random range|` `|`ra,b` or `ra,b,c`|`r10`|r as in random|Appends `a` random integers from `b` to `c`

### Sets

Symbol|Set|Etymology|Containment
------|---|---------|-----------
`N`|Inclusive natural set|Natural set symbol|All integers > 0
`Ṇ`|Exclusive natural set|Natural set symbol|All integers ≥ 0
`R`|Real set|Real set symbol|All real numbers
`P`|Prime set|P as in Prime|All prime numbers
`□`|Square set|Geometric|All square numbers
`S`|Stack set|S as in Stack|All numbers in the stack