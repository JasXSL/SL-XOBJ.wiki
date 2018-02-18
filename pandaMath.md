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
| Operator | Description |
|---|---|
| +- | Addition/Subtraction |
| */ | Multiplication/Division |
| ^ | Exponents |
| () | Parentheses |

### Built in functions

| Function | Description |
|---|---|
| RAND(n) | Returns a random float between 0 and n |
| CEIL(n) | Rounds n up |
| FLOOR(n) | Rounds n down |
| ROUND(n) | Rounds n to the nearest whole |

### pmathApplyConsts( string input, list consts )

* string input : The math string like "1+n"
* list consts : The constants to use. A strided list of key, value like ["n", 1]

Replaces constants in input with consts. You can use it in pandaMath like so:

    pandaMath(pmathApplyConsts("1+n", ["n", 1])) // Returns 2.0
