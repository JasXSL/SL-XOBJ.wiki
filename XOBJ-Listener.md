The XOBJ listener is the standard way to accept method calls from outside a linkset, using llListen. Most often added to a project #ROOT script.

## Install
In state entry add `initiateListen();` to set up the default XOBJ listener.

Anywhere directly under a state (usually `default{}`), add `#include "xobj_core/_LISTEN.lsl"` to add the listen event. You can now use `runMethod( key target, string moduleName, integer method, list arguments, string callback )` with target being the linkset or user it is attached to.

## Configure
