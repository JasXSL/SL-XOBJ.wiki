Some macguffins about basic code formatting. This only goes for committing code to JasX projects. For your own projects you can use any formatting you want, but try to remain consistent.

# Required

## Indentations
Indent using tabs.

## Curly braces
Use curly braces on the same line as the statement. Ex: 
<pre>
if( a ){
    someCode
}
</pre>

# Optional
I suggest the logic/data separation structure courtesy of Toonie:

## logic
* Separate logic and data with space: `if( a == 0 )`, `someFunction( arg1, arg2 ){}`
* Single calls are handled by a newline:
<pre>
if( a )
    b();
</pre>
* Multiple calls are padded with a newline
<pre>
if( a ){
 
  b();
  c(); 

}
</pre>
* Chunk related blocks of code together and comment above them:
<pre>
if( a, b ){
   
  // Do this on A
  a = a+1;
  output(a);

  // Do something else on B
  a += b;
  output(b);  

}
</pre>