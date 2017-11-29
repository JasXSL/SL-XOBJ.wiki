1. Create a subfolder under your includes on disk. Ex: `C:\LSL\MyFirstProject`
2. Create a file in that folder and name it `_core.lsl`
3. In the first line of _core.lsl enter `#include "xobj_core/_ROOT.lsl"`
4. Save your file.
5. Create a new script in SL and name it `#ROOT`. #ROOT will serve as the standard input. On the first line, enter `#include "MyFirstProject/_core.lsl"` and save. For root implementation examples, see the #ROOT implementations readme.