**libJasPre** is a library of (mostly) [preprocessor macros](Preprocessor Macros).

Please be aware that **vectors and lists entered as macro arguments will need to be wrapped with ()** due to an issue in the preprocessor itself. Such as:

    count(([1,2,3,4]))
    list_shift_each(([1,2,3,4]), val, vector v = (<1,1,1>);)

## Non-functions ## 
These are simple short-hand redefinitions of already existing LSL. Primarily added to save keystrokes or because you're used to using them in other languages.

| Macro | Arguments  |  LSL  |  Description  |
|---|---|---|---|
| elseif  | N/A  |   | Shorthand form for "else if"  |
| elif  | N/A  |   | Shorthand form for "else if"  |
| true   | N/A  |   | Lowercase version of TRUE  |
| false | N/A | | Lowercase version of FALSE |
| null | N/A | | Equal to an empty string "", not to be confused with JSON_NULL |
| NULL | N/A | | Uppercase version of above |
| bool | N/A | | Alias of integer |
| str | N/A | | Shorthand form of string |
| int | N/A | | Shorthand form of integer |
| l2i | (list)input, (int)index | | Shorthand form of llList2Integer() |
| l2v | (list)input, (int)index | | Shorthand form of llList2Vector() |
| l2f | (list)input, (int)index | | Shorthand form of llList2Float() |
| l2s | (list)input, (int)index | | Shorthand form of llList2String() |
| l2k | (list)input, (int)index | | Shorthand form of llList2Key() |
| l2r | (list)input, (int)index | | Shorthand form of llList2Rot() |
| count() | (list)input | | Shorthand form of llGetListLength() |

## Functions ##
These are functions in macro form. There is usually a vast memory benefit of using these over regular LSL functions.

| Macro | Arguments  |  LSL  |  Description  |
|---|---|---|---|
| floor() | (number)input | | Shorthand form of ((int)(input)), runs faster than llFloor |
| parseInt() | (var)input | | Alias of above |
| 

## Iterators ##
These are iterator macros built to save keystrokes. fnAction is always the block of code you wish to run each iteration. Example:

<pre>
links_each(nr, name,
  llOwnerSay("Link nr "+(str)nr+" is named: "+name);
)
</pre>

| Macro | Arguments  |  LSL  |  Description  |
|---|---|---|---|
