# NewStack Tutorial (page 2)

[page 1]

[page 1]: https://github.com/LyamBoylan/NewStack/wiki/Tutorial-1

***

    [4Σ(-1)^x/(2x+1) 0 ∞]
*A NewStack program that calculates pi with the Gregory series.*

***

**Contents:**
* [Non-closed form inputs](#5-non-closed-form-inputs)  

## 5. Non-closed form inputs

Three very useful functions are the summation, product, and indefinite integral. Since they all evaluate to a single number, these functions are used in conjunction with other functions (such as the append function).

Symbol|Function|Usage
------|--------|-------
`Σ`|Summation| `Σf a b\|`
`∏`|Product| `∏f a b\|`
`∫`|Indefinite integral| `∫f a b\|`

*Where `f` is the formula (with variable `x`), `a` is the lower bound, and `b` is the upper bound.*

Since these act as numbers, they can be manipulated just as such. Here are some examples.

    [∫x^2 0 1|]                                >> 0.33333...
    [3∫x^2 0 1|,∫x^2 0 1|3]                    >> 1, 1
    [Σx 0 100|]                                >> 5050
    [∏(4x^2-1)/(4x^2) 1 ∞|Σ(-1)^x/(2x+1) 0 ∞|] >> 0.5