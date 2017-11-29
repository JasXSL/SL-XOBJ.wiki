DB3 introduces a concept of shared vars. Shared vars are essentially prim media params stored on a database prim. Each face of this prim will then be known as a "table". In order to prevent data-overwriting, **a table should only be written to from a single module.** Each DB prim can serve up to 9 tables at a time (using a 9-sided box), each table can store 2111 bytes of data minus (script_name_length+1).

DB3 can be used used to offload large chunks of data out of memory, and only grab it when needed. A script that gets JSON data from a webserver might choose to put a large JSON object into the prim DB which can then be read synchronously by any script in the linkset.

Keep in mind that DB3 and JSON parsing is a lot slower than storing variables directly in a script's global scope. The primary use case is for large chunks of data only needed sporadically, like config data received from an external source.

<pre>
// Simple get:    
string species = db3$get("got Bridge", ["species"]);
// Simple set:
db3$set(["species"], llList2Json(JSON_ARRAY, (["cat", "dog", "doge"])));
</pre>
 
## Install   
First off you need to create a DB prim:

1. Create a new cube and name it DB0
2. Set the cube's path-cut begin to 0.1
3. Set the cube's hollow to any value above 0
4. Note that this works on any prim, but more faces = more tables per prim. A box shaped this way is the only prim in SL with 9 faces.
5. Make your object fully transparent and link it to your linkset (ex: your HUD)
6. Please note that textures on this prim will not be visible, so keep it hidden<br />(Protip: Setting the cube's physics shape to convex-hull will help you save prims if the linkset is rezzed)<br />Note: If you get an error about DB being full, you can create additional database prims, just name them DB1, DB2 etc

Add the code: 

1. At the first line of your #ROOT script add #define SCRIPT_IS_ROOT
2. In state_entry of the #ROOT script put something like
<pre>
    list tables = [
	"#ROOT",
	"got Bridge"
    ];
    db3$addTables(tables); 
</pre>
3. This will create tables for the #ROOT script and "got Bridge" script. You can also add custom names that can be written to with `DB3$setOther(str script, list index, var data)`
4. Before you can call any DB3$get/set commands on other scripts you need to wait for the code to be initialized. In the link message section of #ROOT you can put something like:

<pre>
    if(method$isCallback){
	if(SENDER_SCRIPT == "#ROOT" && METHOD == stdMethod$setShared){
	    // Tables have been created here. Other scripts can now access these tables.
	    //qd("Tables created: "+mkarr(PARAMS));
	    resetAllOthers();
	}
        return;
    }
</pre>
This will reset all modules in the linkset once the tables have been created, allowing you to use DB3 immediately within state_entry of these scripts.