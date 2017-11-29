The XOBJ touch listener is the standard way to accept touch events for the entire linkset, using touch_start and touch_end. Most often added to a project #ROOT script.

Implementing it is as simple as raising evt$TOUCH_START and evt$TOUCH_END events. Example implementation:
<pre>
    touch_start(integer total){
        if(llDetectedKey(0) != llGetOwner())return;
        string ln = llGetLinkName(llDetectedLinkNumber(0));
        string desc = (string)llGetLinkPrimitiveParams(llDetectedLinkNumber(0), [PRIM_DESC]);
        raiseEvent(evt$TOUCH_START, llList2Json(JSON_ARRAY, [llDetectedLinkNumber(0), llDetectedKey(0)]));
    }
    touch_end(integer total){ 
        if(llDetectedKey(0) != llGetOwner())return;
        raiseEvent(evt$TOUCH_END, llList2Json(JSON_ARRAY, [llDetectedLinkNumber(0), llDetectedKey(0)]));
    }
</pre>

You can technically change the arguments passed along with the event. But the default arguments are [int linkNr, key clicker]