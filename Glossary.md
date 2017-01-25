| Term | Explanation |
|---|---|
| Module/Package/Script | Name of a script in your project. The script in SL should have the same name as your header/package lsl files. Ex: The module "got Status" should have the header file "got/classes/got Status.lsl" & optionally a package file "got/classes/packages/got Status.lsl". The can then be called by name. |
| Header File | A header file is a file on your drive that describes your module, defines methods, events and macros. The header file should be included in your _core.lsl file, which means all definitions in your header files can be used anywhere in your project |
| Package File | An optional file if you want to share or keep your actual module code on drive. Ex: "got/classes/packages/got Status.lsl". If you use a package file your can essentially write your code in SL as <pre>
    #include "path/to/_core.lsl";
    #include "path/to/classes/packages/my Package.lsl"
</pre>
| Method | A standard input for a module, received within the XOBJ linkmessage handler to execute some code. |
| Method Macro | A shortcut of running a method, such as ``Dialog$spawn()`` |
| Event | A way of sending data from a script to an entire linkset |
| DB3 | A feature that lets you read/write large amounts of data onto a prim |
| #ROOT | The standard input manager for XOBJ. Should contain the majority of the linkset's LSL events to reduce the memory of your other modules. |
