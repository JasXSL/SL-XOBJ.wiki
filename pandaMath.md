pandaMath is a function that turns a string of math into a float.

    pandaMath( string math )
    
### pandaMath( string math )

* math : The formula you want to use like "1+1"

### Preprocessor settings

You can define the following items in the preprocessor to change the behavior:

* `#define PMATH_IGNORE_PARENTHESES` Ignores the parentheses code, saving time and memory if you do not need parenthesis support
* `#define PMATH_CONSTS varName` Allows you to use constants in your formulas. This defines the name of a global list variable to use. The list variable has a stride of 2: string label, float value.


### Examples

<pre>
pandaMath("3*3") returns 9.0000000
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
| \| | Bitwise OR | `1\|2` = 3 |
| >< | Greater than/Less than | `3>4` = 0 `3<4` = 1 |
| == | Comparison. There is no != | `3==3` = 1 `!(3==2)` = 1 |

### Built in functions

These functions can be used. You can save time and resources by not using a parentheses with a single number. Do NOT use spaces. Functions are run immediately after parentheses. For an example. If you want a single number rounded up you can use: `CEIL0.5` or `CEIL.5`. This does not work for constants. With constants you must use parentheses `CEIL(n)`

| Function | Description | Example |
|---|---|---|
| RAND(n) | Returns a random float between 0 and n | `RAND1` = 0 to 1 |
| CEIL(n) | Rounds n up | `CEIL.2` = 1 |
| FLOOR(n) | Rounds n down | `FLOOR.8` = 0 |
| ROUND(n) | Rounds n to the nearest whole | `ROUND.6` = 0 |
| ! | Converts a value of 0 to 1, any other value to 0 | `!0` = 1 |
| ~ | Flips bits of a number. | `~3&5` = 4 |
| COS(n) | Cosine | `COS(3.1415/2)` ~= 0 |
| SIN(n) | Sine | `SIN(3.1415/2)` ~= 1 |
| ABS(n) | Absolute | `ABS-0.5` = 0.5 |
| SWRT(n) | Square root | `SQRT16` = 4 |

### Using constants
To use constants you must first add a preprocessor definition at the top of your script above any includes: `#define PMATH_CONSTS varName`. varName needs to resolve to a global list variable. Global is used to reduce memory cost caused by recursion. Example:

<pre>
#define PMATH_CONSTS CO     // Const definition must be on top
#include "xobj_core/_ROOT.lsl"
list CO = [];
default{
    state_entry(){
        CO = [
            "π", PI,
            "me", 9,
            "notice", 60
        ];
        float out = pandaMath("notice+me+SIN(π)");
        llSay(0, "Result: "+(string)out);
        CO = [];    // Clear memory
    }
}
</pre>


### Caveats

* You can not use spaces in your formula!
* Your formula must be properly formatted math, otherwise the result will be wrong.
* Exponents are handled in sequential order, not in the standard order of operations. This means that 2^3^2 will return 64 instead of 512. You can use a parentheses if you need the proper behavior 2^(3^2)