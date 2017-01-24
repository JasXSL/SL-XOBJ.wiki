multiTimer is a function set in [libjas](libJas) which allows you to run multiple timers from a single script.

### Setup
1. Add a timer event to any state you want to use it in: <pre>timer(){multiTimer([]);}</pre>
2. Create a new function: <pre>timerEvent(string id, string data){ llSay(0, "Timer "+id+" timed out. Data was: "+data); }</pre> If you are an advanced user, timerEvent can be implemented as a preprocessor macro, and will save you 512 bytes if you do so compared to using LSL functions.

### Usage
* Set a timer to go off after 2 seconds and then stop: <pre>multiTimer(["testTimer", "This is test timer data", 2, FALSE]);</pre>
* Set a timer to go off EVERY 2 seconds until manually turned off: <pre>multiTimer(["testTimer", "This is test timer data", 2, TRUE]);</pre>
* Remove a timer: <pre>multiTimer(["testTimer"]);</pre>
