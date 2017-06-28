# Catalog of NewStack Functions

Here you'll find every NewStack function and their symbol, etymology, input, and meaning.

To learn more about them, visit the [tutorial].

[tutorial]: https://github.com/LyamBoylan/NewStack/wiki/tutorial-1 

***

**Contents:**
* [Constants](#constants)  
* [Common Functions](#common-functions)  
  * [Transformations](#transformations)  
  * [Stack manipulation](#stack-manipulation)  
  * [Reducers](#reducers)  
  * [Other functions](#other-functions)  
* [Printing](#printing) 
* [Ranges and Sets](#ranges-and-sets)  
  * [Ranges](#ranges)  
  * [Sets](#sets)  
* [Loops and Statements](#loops-and-statements)  
* [Numerical Functions](#numerical-functions)  
  * [Closure-less Functions](#closure-less-functions)  

***
## Constants

These are all the constants that are manipulated and registered by the NewStack language.

Symbol|Name|Value|Etymology
------|----|-----|---------
`j`|Imaginary unit|*i*|Common Computational *i*
`π`|Pi|3.14159...|Symbol for pi
`τ`|Tau|6.28318...|Symbol for tau
`η`|Eta|1.57079...|Common for half pi
`∞`|Infinity|100000...|Infinity symbol
`ε`|Epsilon|0.00000...1|Symbol for infinitesimal
`½`|One half|0.5|Fraction
`e`|Euler's constant|2.71828...|Symbol for e
`φ`|Golden ratio or phi|1.61803...|Symbol for phi
`L`|Stack length|Current length of stack|L as in Length
`ᵢ`|Input|User's input|i as in input
`x`|Variable|Current variable|Common variable symbol
`n`|0-Index|Current element's 0-based index|Common variable symbol
`ṅ`|1-Index|Current element's 1-based index|Common variable symbol

*If you have a suggestion, feel free to contact me.*

***
## Common functions

These are functions commonly used in NewStack.

### Transformations

Below are functions that transform the stack, but do not alter the length of the stack.

Symbol|Function|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`→`|Shift right|` `|`none` or `→a`|`→7 `|Directional|Shifts stack right `a` times
`←`|Shift left|` `|`none` or `←a`|`←7 `|Directional|Shifts stack left `a` times
`ᴙ`|Reverse|`none`|`none`|`ᴙ`|Reverse r as in reverse|Reverses stack
`$`|Sort|`none`|`none`|`$`|S as in Sort|Sorts stack numerically
`O`|Operation|` `|`O~formula~`|`O2x+2 `|O as in operation|Performs operation on entire stack
`ᵴ`|Swap|` `|`ᵴa,b` or `ᵴa,b,c,...`|`ᵴ0,8 `|s as in swap|Swaps element `a` with element `b`
`B`|Boolean test|` `|`B~boolean~`|`Bx<2`|B as in Boolean|Changes each element `x` to the `boolean`


### Stack manipulation

Here are functions that add or remove elements from the stack.

Symbol|Function|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`[`|Append|`]`|`[a]` or `[a,b,c,...]`|`[1,45,π]`|Array-like|Add number or list to stack
`Đ`|Delete|`none`|`none`|`Đ`|D as in Delete|Clear the current stack
`p`|Pop bottom|` `|`none` or `pa`|`p2 `|p as in pop|Pops bottom elements
`q`|Pop top|` `|`none` or `qa`|`q2 `|Mirror of p|Pops top elements
`¹`|Append 1|`none`|`none`|`¹`|1 is appended|Appends 1 to stack
`Ƀ`|Boolean test|` `|`Ƀ~boolean~`|`Ƀx<2`|B as in Boolean|Removes each element `x` if it does not satisfy the `boolean`
`ᵢ`|Append input|`none`|`none`|`ᵢ`|i for input|Appends user input to stack
`:`|Factor|`none`|`none`|`:`|Used in ratios, related to factoring|Replaces each element with list of factors
`Y`|Split|`none`|`none`|`Y`|Geometric split|Replaces each element with list of digits
`©`|Duplicate|`none`|`none`|`©`|c as in copy(right)|Duplicates stack
`u`|Neutral unique|`none`|`none`|`u`|u as in unique|Removes duplicate numbers
`U`|Hostile unique|`none`|`none`|`U`|U as in Unique|Keeps only unique numbers

### Reducers

Reducing functions convert the stack into one number.

Symbol|Function|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`Σ`|Summation|`none`|`none`|`Σ`|Sum symbol|Sums the stack into one element
`∏`|Product|`none`|`none`|`∏`|Product symbol|Multiplies entire stack
`m`|Minimum|`none`|`none`|`m`|m as in minimum|Gets minimum
`ṁ`|Maximum|`none`|`none`|`ṁ`|m as in maximum|Gets maximum

### Other functions

Symbol|Function|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`E`|Edit element|` `|`Eb` or `Ea,b`|`E0,x+1 `|E as in Edit|Changes the element at index `a` to the value `b`.
`ḟ`|Define function|` `|`ḟ~formula~`|`ḟ2x-3 `|f as in function|Changes the custom function to the desired `formula`

***
## Printing

At the end of every program, NewStack prints the stack. *Hostile* print functions stop this from happening. *Neutral* functions don't.

Symbol|Print type|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`Ƥ`|Hostile number|`Ƥ`|`ƤaƤ`|`Ƥ22Ƥ`|P as in Print|Print `a`, and disable final print
`ƥ`|Neutral number|`ƥ`|`ƥaƥ`|`ƥ22ƥ`|P as in Print|Print `a`
`Ṗ`|Hostile index|` `|`Ṗa`|`Ṗ2 `|P as in Print|Print element at index `a`, and disable final print
`ṗ`|Neutral index|` `|`ṗa`|`ṗ2 `|P as in Print|Print element at index `a`
`Ṕ`|Hostile reverse index|` `|`Ṕa`|`Ṕ2 `|P as in Print|Print element at index `a` from the back, and disable final print
`ṕ`|Neutral reverse index|` `|`ṕa`|`ṕ2 `|P as in Print|Print element at index `a` from the back

***

## Ranges and sets

Ranges and sets are ways to append large repetitious values, or test what numbers fall into these sets.

### Ranges

Ranges are functions that append an arbitrary amount of numbers from a set to the stack.

Symbol|Function|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`N`|Exclusive natural range|` `|`Na`|`N100`|Natural set symbol|Appends the natural numbers 1 to `a`
`Ṇ`|Inclusive natural range|` `|`Ṇa`|`Ṇ100`|Natural set symbol|Appends the natural numbers 0 to `a`
`Z`|Integer range|` `|`Za,b`|`Z3,9`|Integer set symbol|Appends the integers `a` to `b`
`R`|Exclusive range|` `|`Ra,b,c`|`R0,1,0.1`|R as in Range|Appends the numbers `a` to `b-c` with step `c`
`Ṛ`|Inclusive range|` `|`Ra,b,c`|`R0,1,0.1`|R as in Range|Appends the numbers `a` to `b` with step `c`
`r`|Random range|` `|`ra,b,c` or `ra,c`|`r10`|r as in random|Appends `a` random integers from `b` to `c`

### Sets

Sets are used for boolean values; to test if a number is an element of such set.

Symbol|Set|Etymology|Containment
------|---|---------|-----------
`N`|Inclusive natural set|Natural set symbol|All integers > 0
`Ṇ`|Exclusive natural set|Natural set symbol|All integers ≥ 0
`R`|Real set|Real set symbol|All real numbers
`P`|Prime set|P as in Prime|All prime numbers
`□`|Square set|Geometric|All square numbers
`S`|Stack set|S as in Stack|All numbers in the stack

***

## Loops and statements

Loops and statements are chunks of code that run in ways defined by their input.

Symbol|Statement|Closure|Input|Example|Etymology|Use
------|--------|-------|-----|-------|---------|---
`Ī`|If statement|`Ɨ`|`Ī~boolean~{~code~Ɨ`|`Īx>2{[1]Ɨ`|I as in If|Runs `code` if `boolean` is true
`F`|For loop|`Ⅎ`|`Fa{~code~Ⅎ`|`F10{[1]Ⅎ`|F as in for|Runs `code` for `a` iterations
`W`|While loop|`M`|`W~boolean~{~code~M`|`WL<10{[1]M`|W as in while|Runs `code` forever while `boolean` is true
`Ẇ`|Do while loop|`Ṁ`|`Ẇ~boolean~{~code~Ṁ`|`ẆL<10{[1]Ṁ`|W as in while|Runs `code` until `boolean` is false

## Numerical functions

Numerical functions define mathematical functions that take an input of 1 or more numbers (and formulas). They are treated as numbers once computed.

*All functions have a closure of* `}`

Symbol|Function|Input|Example|Etymology|Use
------|--------|-----|-------|---------|---
`I`|Element at|`Ia}`|`I2}`|Common symbol for element|Get element at index `a`
`i`|Index of element|`ia}`|`i2}`|Common symbol for element|Get first index of element `a`
`!`|Factorial|`!a}`|`!3}`|Factorial symbol|Get element at index `a`
`c`|Choose|`ca,b}`|`c7 3}`|c as in choose|`a` choose `b`
`ʁ`|Random|`ʁa,b` or `ʁb}`|`ʁ10}`|R as in Random|Random number between `a` and `b`
`f`|Custom function|`fa}`|`f9}`|f as in function|Custom function of `a`
`ᴇ`|Base 10 exp|`ᴇa}`|`ᴇ2}`|Common base 10 symbol|10 to the power of `a`
`ₑ`|Base e exp|`ₑa}`|`ₑ2}`|e as in Euler's constant|e to the power of `a`
`√`|Root|`√a}` or `√a b}`|`√2}`|Radical symbol|Take the `b`th root of `a`
`∂`|Derivative|`∂~formula~ a b}`|`∂x^2 1}`|Partial derivative symbol|Take the `b`th derivative of `formula` at x = `a`
`Σ`|Summation|`Σ~formula~ a b}`|`Σx^2 0 100}`|Summation symbol|Sum from x = `a` to `b` of formula
`∏`|Product|`∏~formula~ a b}`|`∏(1/x) 1 5}`|Product symbol|Product of from x = `a` to `b` of formula
`∫`|Integral|`∫~formula~ a b}`|`∫x^2 0 1}`|Integral symbol|Integral of `formula` from x = `a` to `b`
`Ẽ`|Equivalence|`Ẽ~formula1~ ~formula2~ a b}`|`Ẽ2}`|E as in equals|Find value of x = `a` where `formula1` = `formula2`
`ₒ`|Composite|`ₒ~function of a~ b}`|`ₒ√16} 2}`|Composite function symbol|Evaluate `function` for `a` for `b` iterations
`;`|Greatest factor|`;a}`|`;36}`|Similar to `:`, a symbol for ratios (used in "divides boolean")|Find greatest factor of `a` (excluding `a`)

### Closure-less Functions

Closure-less functions are functions for golfing that do not have a closing symbol. The often only take simple literal inputs.

Symbol|Function|Input|Example|Etymology|Use
------|--------|-----|-------|---------|---
`s`|Simplified element at|`sa`|`s2`|S for simple, and stack|Get element at index `a` (literal integers only!)
`ƨ`|Reversed simplified element at|`ƨa`|`ƨ2`|S for simple, and stack|Get element at index `a` from the back (literal integers only!)