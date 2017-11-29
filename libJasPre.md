**libJasPre** is a library of (mostly) [preprocessor macros](Preprocessor-Macros).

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
| mkobj() | (list)input | | Shorthand form of llList2Json(JSON_OBJECT, input) |
| mkarr() | (list)input | | Shorthand form of llList2Json(JSON_ARRAY, input) |
| PP() | (int)prim, (list)params | | Shorthand form of llSetLinkPrimitiveParamsFast(prim, params) |
| detOwnerCheck | N/A | | Shorthand form of if(llDetectedKey(0) != llGetOwner())return; Handy to place at the start of any llDetected function to check if the owner touched it |
| idOwnerCheck | N/A | | Shorthand form of if(llGetOwnerKey(id) != llGetOwner())return; Handy to place at the start of listen() provided the key is named id |
| jVal() | (str)json, (list)index | | Alias of llJsonGetValue(obj, index) |
| j() | (str)json, (var)index | | Alias of llJsonGetValue(obj, [index]) |
| js() | (str)json, (list)index, (str)val | | Alias of llJsonSetValue(json, index, val)


## Functions ##
These are functions in macro form. There is usually a vast memory benefit of using these over regular LSL functions.

| Macro | Arguments  |  LSL  |  Description  |
|---|---|---|---|
| floor() | (number)input | | Shorthand form of ((int)(input)), runs faster than llFloor |
| parseInt() | (var)input | | Alias of above |
| randEleme() | (list)input | | Returns a random element from input as a string |
| explode() | (str)delim, (str)input | | Turns input into an array using delim as a delimeter |
| implode() | (str)delim, (list)input | | Joins input into a string using delim as a delimeter |
| tr() | (str)input | | Trims whitespace at both ends of a string |
| trim() | (str)input | | Alias of above |
| isset() | (str)input | | Returns TRUE if input is not "" or JSON_INVALID |
| algo() | (str)math, (str)jsonVars | / | Requires libjas (standard). Turns a math equation into a float. Sort of slow and costs a lot of memory. Vars can be a JSON object with variables. Such as <pre>algo("D*3", "{\"D\":3}") returns 9</pre> |
| roundTo() | (float)nr, (int)decimals | | Rounds a number to decimals nr decimals and returns it as a string. |
| timeSnap() | void | | Returns the 9 least significant numbers of a unix timestamp with 1/10th of a second precision. |
| memLim() | (float)multi | | Sets memory limit to llGetUsedMemory()*multi |
| triggerSoundOn() | (key)targ, (key)sound, (float)vol | | Triggers a sound from the script location, but only targ can hear it |
| prPos() | (key)targ | | Returns the prim/agent global position |
| prRot() | (key)targ | | Returns the prim/agent global rotation |
| prDesc() | (key)targ | | Returns the prim/agent description |
| prLinkedToMe() | (key)targ | | Returns TRUE if targ is linked to me |
| prRoot() | (key)targ | | Returns the prim/agent linkset root key |
| prAttachPoint() | (key)targ | | Returns the prim attachment point |
| prSpawner() | (key)targ | | Returns the UUID of the prim/agent that rezzed targ |
| mySpawner() | (key)targ | | Returns the UUID of the prim/agent that rezzed the object the script is in |
| prAngX() | (key)object, (float)ret | | Creates a new float var named whatever you name ret. With the value being the angle offset from the script's positive X. If object is directly ahead, ret is 0. Behind, ret is PI. Keep in mind ret might be negative. Use llFabs(ret)>PI_BY_TWO to check if the object is behind the script object/agent. You can use the myAng functions to check if AN OBJECT is behind YOU.|
| prAngZ() | (key)object, (float)ret | | Same as above but checks positive Z instead. |
| myAngX() | (key)object, (float)ret | | Creates a new float var named whatever you name ret. With the value being the script's position relative to object's positive X. If object is directly ahead, ret is 0. Behind, ret is PI. Keep in mind ret might be negative. Use llFabs(ret)>PI_BY_TWO to check if the object is behind the script object/agent. You can use the myAng functions to check if YOU are behind an object. |
| myAngZ() | (key)object, (float)ret | | Same as above but checks positive Z instead. |
| vecBetween() | (vector)a, (vector)b, (float)distance | | Returns a point that is distance meters between a and b. |
| vecFloor() | (vector)input | | Rounds down all values of a vector to the nearest whole |
| vec2int() | (vector)input | | Turns a vector (max <255,255,8192>) into an integer. If the vector has decimals, those are rounded down. |
| int2vec() | (int)input | | Converts an integerized vector back to an int


## Iterators ##
These are iterator macros built to save keystrokes. fnAction is always the block of code you wish to run each iteration. Example:

<pre>
links_each(nr, name,
  llOwnerSay("Link nr "+(str)nr+" is named: "+name);
)
</pre>

| Macro | Arguments  |  LSL  |  Description  |
|---|---|---|---|
| list_each() | (list)input, (int)iterator, (str)val, fnAction | | Creates a new scope and puts a for loop. Ex: list_each(myList, i, name, llSay(0, name);) |
| list_shift_each() | (list)input, (str)val, fnAction | | Creates a while loop where it shifts off the first value of input each iteration and makes a string named whatever you named the val argument with the shifted off entry. |
| links_each() | (int)linknum, (str)linkName, fnAction | | Iterates over links in the script's linkset. |
