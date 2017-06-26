# NewStack Tutorial (page 2)

[page 1]

[page 1]: https://github.com/LyamBoylan/NewStack/wiki/Tutorial-1

***

    [4Σ(⁻)^x÷2x⁺ 0 ∞]

    Ṇ∞ O(⁻)^x÷2x⁺ Σ4
*Two separate NewStack programs that calculate pi with the Gregory series.*

***

**Contents:**
* [Non-closed form inputs](#5-non-closed-form-inputs)  
* [Stack modifications](#6-stack-modifications)  
  * [Stack transformations](#stack-transformations)  
  * [Other transformations](#other-transformations)  

## 5. Non-closed form inputs

Three very useful functions are the **summation**, **product**, and **indefinite integral**. Since they all evaluate to a single number, these functions are used in **conjunction** with other functions (such as the **append function**).

Symbol|Function|Usage
------|--------|-------
`Σ`|Summation| `Σf a b\|`
`∏`|Product| `∏f a b\|`
`∫`|Indefinite integral| `∫f a b\|`

*Where `f` is the formula (with variable `x`), `a` is the lower bound, and `b` is the upper bound.*

Since these act as **numbers**, they can be manipulated just as such. Here are some examples.

    [∫x^2 0 1|]                                >> 0.33333...
    [3∫x^2 0 1|,∫x^2 0 1|3]                    >> 1, 1
    [Σx 0 100|]                                >> 5050
    [∏(4x^2-1)/(4x^2) 1 ∞|Σ(-1)^x/(2x+1) 0 ∞|] >> 0.5

## 6. Stack modifications

The summation and product function also have a **secondary** use. When used out of conjunction with other functions, they represent their own **function**. The summation function simply **sums** the stack, while the product function takes the **product**. Let's say we want to sum the first 100 **natural numbers**, but **excluding** the numbers 1 through 10. An easy way to do this would be to add an **integer range** `Z` from 11 to 100: `Z11,100 `. And attach the **summation function**:

    Z11,100 Σ >> 4995

or

    Z11,100|Σ >> 4995

*Notice the closing indicator for the `Z` function.*

Since there is always many **different way**s to approach a problem in NewStack. Here are a few other ways to achieve this. As always, some ways are more **efficient** than others.

    [Σx 11 100|]      >> 4995
    [-Σx 1 10|]N100 Σ >> 4995

### Stack transformations

Sometimes it's necessary to have a certain order in the stack. For example, let's say we have a stack filled with many seemingly random numbers. We can easily sort the stack with the sort function `$`.

*Without sorting:*

    N10 [-2,0.1,3,99,401,2^3,4.99,-82,π] >> 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, -2, 0.1, 3, 99, 401, 8, 4.99, -82, 3.14159...

*With sorting:*

    N10 [-2,0.1,3,99,401,2^3,4.99,-82,π]$ >> -82, -2, 0.1, 1, 2, 3, 3, 3.14159..., 4, 4.99, 5, 6, 7, 8, 8, 9, 10, 99, 401

You can also sort something in reverse order by combining it with the reverse function `ᴙ`.

    N10 [-2,0.1,3,99,401,2^3,4.99,-82,π]$ᴙ >> 401, 99, 10, 9, 8, 8, 7, 6, 5, 4.99, 4, 3.14159..., 3, 3, 2, 1, 0.1, -2, -82

### Other transformations

To clear an array, simply use the delete function `Đ`.

    [1,2,3,4] [37] >> 1, 2, 3, 4, 37
    [1,2,3,4]Đ[37] >> 37

You can swap to elements' positions by using the swap function `ᵴ`. It takes two inputs (separated by commas). NewStack used 0-based indexing (the first element is indicated by index zero, and so on). 

    Ṇ10       >> 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
    Ṇ10 ᵴ0,10 >> 10, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0

NewStack also uses negative indexing to wrap around. So you can index the last element with `-1`.

    Ṇ10 ᵴ0,-1 >> 10, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0
    Ṇ10 ᵴ-1,0 >> 10, 1, 2, 3, 4, 5, 6, 7, 8, 9, 0

The swap function also has an ability to take in as many inputs as you want. For example, if you call `ᵴ0,3,2,5`. It replaces the element in your stack at index 0 with the element at index 3, index 3 with index 2, and 2 with 5. 5 wraps around to your first input, and is replaced with index 0.

    Ṇ10 ᵴ0,3,2,5 >> 3, 1, 5, 2, 4, 0, 6, 7, 8, 9, 10

*More tutorials coming soon!*