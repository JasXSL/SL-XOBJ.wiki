These are macros, functions & config definitions that are used within XOBJ itself. They are different to [libjas](libjas) and [libJasPre](libJasPre) in that they're directly related to XOBJ, whereas the libraries are more generic features.

## Configuration
| Definition | Arg | Description |
|---|---|---|
| SCRIPT_IS_ROOT | N/A | Should only be defined at the top of your #ROOT script |
| USE_EVENTS | N/A | Enables the [event listener](Events) in the script. |
| OVERRIDE_TOKEN | N/A | Overrides the default listener token generator. See [Securing XOBJ](Securing XOBJ) for more info |
| SCRIPT_ALIASES | (list)aliases | Allows your script to be accesses through other names. In GoT this can be used for "ms MonsterScript" to accept interact calls meant for "got Localconf" |
| DEBUG | DEBUG_ALL<br>DEBUG_USER<br>DEBUG_RARE<br>DEBUG_UNCOMMON<br>DEBUG_COMMON | Sets the debugging level in a script or project. See [Debugging](Debugging) for more info |
| PC_SALT | (int)salt | Salt for player channel. See [Securing XOBJ](Securing XOBJ) |
| TOKEN_SALT | (int)salt | Salt for com-tokens. See [Securing XOBJ](Securing XOBJ) |
| DISREGARD_TOKEN | N/A | Don't use security tokens. See [Securing XOBJ](Securing XOBJ) |
| 


## Configuration
| Function | LSL | Description |
|---|---|---|
| | | |

## Built in events
| Event | Value | Data | Description |
|---|---|---|---|
| evt$SCRIPT_INIT | -1 | void | Can be raised whenever a module is intialized |
| evt$SCRIPT_TOUCH_START | -2 | (int)prim, (key)id | Can be raised by #ROOT on touch_start |
| evt$SCRIPT_TOUCH_END | -3 | (int)prim, (key)id | Can be raised by #ROOT on touch_end |
| evt$SCRIPT_BUTTON_PRESS | -4 | (int)level&edge | Can be raised by #ROOT on a keyboard button pressed |
| evt$SCRIPT_BUTTON_RELEASE | -5 | (int)~level&edge | Can be raised by #ROOT on a keyboard button released |
| evt$SCRIPT_BUTTON_DOUBLE_PRESS | -6 | (int)level&edge | Can be raised by #ROOT on a keyboard button double tapped |
| evt$SCRIPT_BUTTON_HELD_SEC | -7 | (int)level, (float)sec | Can be raised by #ROOT after a button has been held for sec seconds |



## Linkmessage numbering
Communication in XOBJ is done through linkmessages (even when received from an external source). XOBJ uses a negative integer in the link_message integer entry to determine the base action. As such you cannot use a negative int for llMessageLinked if you need to use llMessageLinked in your project. Here is a list of the current types used.

| Action | NR | Deprecated | Description |
|---|---|---|---|
| RUN_METHOD | -1 | | Runs a method |
| METHOD_CALLBACK | -2 | | Sends a callback |
| EVT_RAISED | -3 | | Sends an event |
| RESET_ALL | -4 | | Resets all XOBJ scripts |
| DB2_ADD | -5 | X | Legacy |
| DB2_UPDATE | -6 | X | Legacy |
| DB2_DELETE | -7 | X | Legacy |
| DB2_REFRESHME | -8 | X | Legacy |
| DB3_ADD | -5 | | Replaces DB2_ADD. Adds a table to DB3 and sends stdMethod$setShared on success to the script that requested it |


