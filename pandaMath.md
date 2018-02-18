pandaMath is a function that turns a string of math into a float. It consumes around 4k of memory without constants. It is separated into 2 functions:

    pandaMath( string math )
    pmathApplyConsts( string input, list consts )

### pandaMath( string math )

* math : The formula you want to use like "1+1"

### Examples

<pre>
pandaMath("3*3") returns 9.0000000
pandaMath("4*D") returns 6.0000
pandaMath("-2*(1+1)") returns -4
</pre>

### Built in operators
| Operator | Description | Example  |
|---|---|---|
| +- | Addition/Subtraction | `1+1-1` = 1 |
| */ | Multiplication/Division | `2*2/2` = 1 |
| ^ | Exponents | `2^2` = 4 (Chains of these do not follow standard order, see caveats) |
| () | Parentheses | `2*(1+1)` = 4 |
| & | Bitwise AND | `3&5` = 1 |
| >< | Greater than/Less than | `3>4` = 0 `3<4` = 1 |
| == | Comparison. There is no != | `3==3` = 1 `!(3==2)` = 1 |

### Built in functions

These functions can be used. You can save time and resources by not using a parentheses with a single number. Do NOT use spaces. Functions are run immediately after parentheses. For an example. If you want a single number rounded up you can use: `CEIL0.5` or `CEIL.5`

| Function | Description | Example |
|---|---|---|
| RAND(n) | Returns a random float between 0 and n | `RAND1` = 0 to 1 |
| CEIL(n) | Rounds n up | `CEIL.2` = 1 |
| FLOOR(n) | Rounds n down | `FLOOR.8` = 0 |
| ROUND(n) | Rounds n to the nearest whole | `ROUND.6` = 0 |
| ! | Converts a value of 0 to 1, any other value to 0 | `!0` = 1 |
| ~ | Flips bits of a number. | `~3&5` = 4 |
| COS(n) | Cosine | `COS(PI/2)` = 0 |
| SIN(n) | Sine | `SIN(PI/2)` = 1 |


### Built in constants
| Constant | Description |
|---|---|
| π | It is PI! (Literally unicode because backwards compatibility) |

### pmathApplyConsts( string input, list consts )

* string input : The math string like "1+n"
* list consts : The constants to use. A strided list of key, value like ["n", 1]

Replaces constants in input with consts. **Do not use uppercase constants!** These will break the built in function if the constant name is a subset of one of the functions' names.  You can use pmathApplyConsts with pandaMath like so:

<pre>
pandaMath(pmathApplyConsts(
    "notice+me+SINπ", 
    [
        "notice", 68,
        "me", 1
    ]
)) = 69
</pre>


### Caveats

* You can not use spaces in your formula!
* Your formula must be properly formatted math, otherwise the result will be wrong.
* Do not use uppercase constants!
* Exponents are handled in sequential order, not in the standard order of operations. This means that 2^3^2 will return 64 instead of 512. You can use a parentheses if you need the proper behavior 2^(3^2)