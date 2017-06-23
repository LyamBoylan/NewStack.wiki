# NewStack Tutorial (page 1)

[page 2]

***

    N10^4 ɃxϵP Ƀx-1ϵ□
*A NewStack program that finds all primes that are one greater than all perfect squares less than or equal to 10000.*

***

**Contents:**
* [The duo](#1-the-duo)  
* [Program structure](#2-program-structure)  
* [The basics](#3-the-basics)  
  * [The append function](#the-append-function-)
  * [Simple formulaic inputs](#simple-formulaic-inputs)  
  * [Complex numbers](#complex-numbers)  
  * [Arrays](#arrays)  
  * [Constants](#constants)  
* [More complicated inputs](#4-more-complicated-inputs)

## 1. The duo

NewStack handles all variables and numbers within a set of arrays called **stacks**. This type of programming is called *stack based*. The act of programming a script entails a series of **functions** that are applied to the stack. *This* type of programming is known as *functional* programming. This dual nature creates a simple, and relatively easy to use language without limiting it's capabilities.

A selling point of NewStack is it's numerous specific and math-based **built-ins**. This is to suit the needs for many applications and code-golfers.

*possible trio coming soon*

## 2. Program structure

*Warning: this area may be subject to vast change*

For the most part, a NewStack program can fit into a single line of code, and often contains little **whitespace**. The position of whitespace in a program is **very important**. It's used for the **parser's** indication of where functions start and stop. Occasionally one might move functions onto separate lines for **clarity**, as it serves the the same purpose as whitespace.

Unless otherwise specified, at the end of every program the stack is printed into the **console**. If only one **element** is left in the stack, just that element will be printed.

## 3. The basics

The best way to learn is through example. So let's go through how NewStack deals with numbers. As you'll figure out, every function has a specific **indicator** (*essentially it's function name*). This is always a **single character**. Some functions have a specific **closing indicator** as well. The rest use whitespace, or a pipe `|` to indicate **closure**.

### The append function `[`

To add a number to your stack (your number work space), start with the append function indicator `[` then add your desired number (ex. `378`, `-10`, or `.32`). Now add the closing indicator `]`. You're program should look something like this:
`[-10]`
When this program is run, it adds the value `-10` to the stack. And after it's finished parsing the stack will be returned. Since we have nothing else in the stack, our program outputs `-10`.

### Simple formulaic inputs

What if you want to input a number **too complex** to hard-write in? Fortunately, you can input numbers with **operations** as well. For example, here are a few programs and their outputs:

*Program >> Output*

    [10^3]         >> 1000
    [1/3]          >> 0
    [1/3.0]        >> 0.33333...
    [2^0.5+3-10%2] >> 4.41421...


Here, we see the the **division** operator `/` outputs an **integer** when not dealing with **floating-point** numbers.

### Complex numbers

Like most languages, NewStack receives and computes the **imaginary** number *i* as `j`. NewStack treats `j` the same way it would treat any other **constant**. 

    [j]   >> 1j
    [1-j] >> 1-1j
    [j^2] >> -1

`1j` is the computer's way of interpreting *i*.

### Arrays

Appending **multiple numbers** to the stack is just as simple as adding **commas**.

    [1,2,3,4,5]  >> 1, 2, 3, 4, 5
    [21,1/9.,-j] >> 21, 0.11111..., -1j

Functions like this can be used as many times as you want, often between other functions. Though some ways are more **efficient** than others. These three programs output the same stack:

    [1,2,3,4,5,6,7]       >> 1, 2, 3, 4, 5, 6, 7
    [1,2,3,4][5,6,7]      >> 1, 2, 3, 4, 5, 6, 7
    [1][2][3][4][5][6][7] >> 1, 2, 3, 4, 5, 6, 7
  
### Constants

NewStack includes many constants represented by **non-ASCII** characters. They're treated just as any other number would. Here are some of the built-in constants and their examples.

Symbol|Value
------|--------
`π`|Pi; the number pi.
`τ`|Tau; twice pi.
`η`|Eta; half pi.
`j`|*i*; the imaginary number.
`∞`|Infinity; a very large number.
`ε`|Epsilon; a very small number.
`½`|0.5; one half.

    [π,½τ,2η] >> 3.14159..., 3.14159..., 3.14159...
    [∞,ε,∞ε]  >> 10000..., 0.00000..., 1

## 4. More complicated inputs

So far any number is quite easy to add. Though sometimes one might want to add a lot of numbers (perhaps even **thousands** or more). That's where **range functions** come in. Ranges are like the **append function**, but for many numbers and sequences at a time. There are **three** main ranges:

Symbol|Range
------|--------
`N`|Natural number range (excluding zero).
`Ṇ`|Natural number range (including zero).
`Z`|Integer range.
`R`|Custom range (excluding upper bound).
`Ṛ`|Custom range (including upper bound).

Let's say we want to add the first 100 **natural numbers** to the stack. What we do is type in `N`, then the desired amount of natural numbers needed (in this case, `100`). Since a range is it's own **function**, we don't need to put the append function `[` before it.

    N100 >> 1, 2, 3, 4, ... 99, 100
    Ṇ100 >> 0, 1, 2, 3, ... 99, 100

The **integer range** works almost exactly the same, except it takes **two inputs** (separated by commas).

    Z-3,2 >> -3, -2, -1, 0, 1, 2

Lastly, The **custom range** works on a similar basis as the integer range, except with a **third input**. This third input is the **increment** between the _lower_ and _upper_ bound.

    R0,1,.25 >> 0, 0.25, 0.5, 0.75
    Ṛ0,1,.25 >> 0, 0.25, 0.5, 0.75, 1

Keep in mind the **closing indicator** for range functions is some sort of **whitespace** (or a pipe `p`). So if you have any functions after that, make sure the closing indicator is **included** at the end.

    N3 Z-1,1 >> 1, 2, 3, -1, 0, 1 
    N3|Z-1,1 >> 1, 2, 3, -1, 0, 1 
    N3Z-1,1  >> NO CLOSURE ERROR

*end of page 1, see [page 2]*

 [page 2]: https://github.com/LyamBoylan/NewStack/wiki/Tutorial-2