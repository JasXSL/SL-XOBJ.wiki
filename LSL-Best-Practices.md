Here are some good code practices to prevent stack heap collisions in LSL. You may notice that a lot of these goes against programming 101, but this is LSL and we'll have to make do with less than 64k.

## Use macros for functions that don't require a subscope

If your function doesn't require bracket {} such as for, if, or while. Use a macro instead. Functions always consume at least 512 bytes in LSL, which adds up pretty quickly. If your function doesn't need an extra scope, it would be wise to rewrite it as a macro. Here's a function that changes the object's name and says something:
<pre>
// As function (memory intensive)
sayAs( string name, string text ){
  llSetObjectName(name);
  llSay(0, text);
}

// As macro (cheap, note the \ allowing you to use multiple lines in macros)
#define sayAs( name, text ) \
  llSetObjectName(name); \
  llSay(0, text);
</pre>


## Don't use functions only once
As I explained before, functions use a lot of extra memory. If define a function and only use it once, it's much better to write it inline.

## Use a #ROOT script to gate nearly all events.
Events are also memory intensive. This is why XOBJ uses a #ROOT file to forward all events.