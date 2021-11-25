Lua scripting for the Cobra is not complicated, the problem is the context where you run your Lua script/code in. Some of these context (like park managers or entity manipulators) require the injection of your Lua script through [ACSE](https://github.com/OpenNaja/ACSE), however; this is not strictly necessary and there are other contexts where the game can be scripted. One of these context being initialized early and available through all the game is the the game database.

The game database
=================

The cobra engine uses a pluggable modular approach for its internal runtime database. Most of the game asset configuration is done and made available through the game database. Whether it is the cost of a Lion in Park Zoo or the list of available dinosaurs in Jurassice World Evolution, the game database holds this information. There a set of database modules pre-defined in the game main script (gamescript), but the database driver can load additional modules throught the initialization process of every content pack. 

## using the game database

There are different ways to interact with the database and perform [CRUD](https://en.wikipedia.org/wiki/CRUD) operations on it while the game is running, but this will happend outside of the context of the main database and will covered later. For now this little introduction will be enough:

To access the game database through the exposed game API all you need to do is require the corresponding module and call its functions, however; the content of the database depends on the game title. For example, we can get an Island definition from the database in Jurassic World Evolution 2 with this code:

```Lua
local GameDatabase = require("Database.GameDatabase")
local islandData = GameDatabase.GetIslandTable('Challenge_01_Taiga')
```
The game database will return the island information that we can now modify at our own will. There are more island related functions in Jurassic World Evolution 2 available, like: AddIsland, RemoveIsland, RemoveAllIslands, SaveIsland, LoadIsland. These functions have been added to the game database by the island database manager, that has been loaded as part of a content pack.

At this point you are wondering: 'ok, but where do I put this code so it gets executed?' The answer is 'you still don't have a Lua context' to run your code in. 

We continue expanding our **ExampleContentPack** project giving it database support. This step is completely optional and only required if you want to have your custom data loaded into the game database. In addition to have our custom Lua code added to the database, our Lua code will be executed inside the game database context. This will be our first Lua execution point for our content pack.

## Game database hot-plug module implementation

The game database allows for hot-plugin definition in two different initialization steps, one being the content merging process and the other one being the database operation.

### The database content merging process

We will create a custom database modular plugin in our content pack to interact with the game during the database initialisation process, the game will try to merge all the database information from all content packs. For that, it will look for any file inside the Init ovl file called 'Databases.{contentpackname}.lua" and load them.

Start with creating the following file ```ExampleContentPack\Init\Databases.ExampleContentPack.lua``` with the following content:
```Lua
-- ExampleContentPack database script
-- This script will hook into the gamedatabase content merging process

-- This little block is required for non-compiled Lua scripts. It re-defines some globals for use within the script
local global = _G
local api = global.api
local debug = api.debug
local table = global.table
local require = require
local string = string
local ExampleContentPackDatabase = module(...)

local tConfig = {

    -- Tell the main game database controller to load the following fdb files
    tLoad = {},

    -- Tell the game to create and/or merge the in-game databases 
    tCreateAndMerge = {},

    }
}
ExampleContentPackDatabase.GetDatabaseConfig = function()
    return tConfig
end
```
Note: Double check the file name and location. 

And there it is, this Lua script will be executed and the function GetDatabaseConfig called once during the game database merging process. It is still too early to have access to most of the game features, and the game data is still being loaded so there is not really much you can do at this point, however; this gives you the scaffolding to modify some of the game information without replacing the original files. 

### Cobra engine game database files

The main game database manager in cobra engine supports different methods to hold its data. While internally it creates a volatile SQLite database, some of the information it handles is saved as tables by their content providers. One of these examples is the Island database manager of Jurassic World Evolution 1 and 2. The island data is not stored in any file and created ad-hoc in memory from a Lua table. Some other modules like the Buildings provider in the same title, stores all the building-related information in a SQLite database. These game databases have the extension .fdb and can be edited with any SQLite browser. Our recommendation is [SQLiteStudio](https://sqlitestudio.pl/).

### Modifying existing game databases

This point is where the game is merging the content, and therefore it is asking to all content packs to provide them with any 'data' that needs to be added to the database. We can use this point in the game execution to modify or add existing data to the game, however; the data being process depends on the game title. 

For a quick test we can extract the fdb from its ovl, edit and modify the attributes we want, inject back in the ovl file using cobra-tools and save it back to its original file, but this change will stop working in the next update of the game when the files are replaced with their newer versions. 

Ideally we want our content to be merged to the original content. The overall process is to select which game .fdb file(s) you want to modify, make a copy of it into your content pack folder, modify to whatever values you want and instruct how to load and merge this database file in our Databases.ExampleContentPackDatabase.Lua

In the case of Jurassic World Evolution 2, the game defines the price for the different buildings in a database from its main content pack called: ```Content0\Main\C0Buildings.fdb```. Extract this file and make a copy in our ```ExampleContentPack\Main\```, and rename the file to ```TestBuildings.fdb```

We now want to modify one of the entries in this database. Open the database, expand the table list and navigate to the table called 'Power'. This table defines how much power a building uses or produces. Lets change the power used by the Hatchery:
- Browse the data of the table 'Power'.
- Find the line that has PWR_Generator in the Building column. 
- Edit the PowerOutput in that row to 300.
- Commit and save the changes in the database.

Now we need to instruct the game to load this file and merge its contents with the existing database. Back to your Databases.ExampleContentPack.lua it is time to add information to the tConfig table. Replace the previous tConfig Table with this one and save the lua file.

```Lua

local tConfig = {

    -- Tell the main game database controller to load the following fdb files
    -- where sSymbol is the fdb name, and the key is the name we will use
    -- to reference this fdb name. We are loading TestBuildings.fdb as 'TestBuildingsFile'.
	-- You can load different tables at this point
    tLoad = {

        TestBuildingsFile = {
		sSymbol = "TestBuildings"
	}

    },

    -- Additionaly, we need to tell the game to create the in-game runtime database
    -- and merge its content. To interact with the database we need to specify the
	-- tables to look from and the prepared
    -- statements to use (the pscollection name):
	-- If the runtime database already exists, the current data will be
	-- merged with the existing one based on the table/colum rules defined
	-- in the database.
    tCreateAndMerge = {


	-- Define the new entry here. This Key will give the name to the table in the game database.
	-- We are modifying the original database called 'Buildings' by the game created in content0.
	-- The in-game databases can be found in the content0\Init\Databases.content0.lua file.
        Buildings = {


		-- Specify our merging content, we loaded as TestBuildingsFile before. You can merge
		-- several databases here as long as they have the same structure. For now we just merge
		-- our single file.
		tChildrenToMerge = {
			"TestBuildingsFile"
		}

        },

    }
}
```

Now we need to pack both the ```Init``` folder into Init.ovl and the ```Main``` folder into Main.ovl again and launch the game, the power generated by the backup generator has changed to the value of your choice.

It is a good idea to remove every other entry in the new database that has not been modified and is not required, this will reduce the merging process errors.

While this method works with fdb files, other databases do not store its data in a file, instead they are stored in a Lua table provided by the database script responsible for it. 

### Adding custom databases

When writting a content pack at some point you might want to introduce your own database files too. The game engine supports that, using a different scheme. This time have to tell the game database that our database file needs to be added to the game and it will be the Main content provider where other mods/content packs can merge their information to.

#### Adding the fdb files 

To add a custom database file to our ExampleContentPack mod, we first need to create the database. It needs to be a SQLite3 database and saved with the .fdb extension in the Main folder and we will name it ```ExampleContent\Main\TestCustomData.fdb```. 

Open the database .fdb file and for this example we will create a table called 'TestTable1' With three columns:
- Column name: "ID", type integer, Primary Key, Unique, Not Null
- Column name: "Name", type string
- Column name: "Value", type string

This SQL sentence will create the table for you:
```
CREATE TABLE TestTable1 (
    Id    INTEGER UNIQUE
                  NOT NULL
                  PRIMARY KEY,
    Name  STRING,
    Value STRING
);
```

We want to have our table populated with some values, so lets go ahead an create a few entries, using IDs starting from 1001 (later we will query the table for these values). In this example I'll add the following entries:
|  ID  | Name |  Value |
|------|------|--------|
| 1001 | Name1| Value1 |
| 1002 | Name2| Value2 |
Note: these values and Ids are not relevant, they are just to showcase the use of a custom database.

Back to our ```ExampleContentPack\Init\Databases.ExampleContentPack.lua``` file, it is time to introduce the new fdb file in the game. Edit the lua file and modify the tConfig table to include the following:

```Lua
local tConfig = {

    -- Tell the main game database controller to load the following fdb files
    -- where sSymbol is the fdb name, and the key is the name we will use
    -- to reference this fdb name. We are loading TestBuildings.fdb as 'TestBuildingsFile'.
	-- Additionally, we are loading our custom fdb file as well
    tLoad = {

        TestBuildingsFile = {
		sSymbol = "TestBuildings"
	},
	TestCustomDataFile = {
		sSymbol = "TestCustomData"
	}

    },

    -- Additionaly, we need to tell the game to create the in-game runtime database
    -- and merge its content. To interact with the database we need to specify the
	-- tables to look from and the prepared
    -- statements to use (the pscollection name):
	-- If the runtime database already exists, the current data will be
	-- merged with the existing one based on the table/colum rules defined
	-- in the database.
    tCreateAndMerge = {


	-- Define the new entry here. This Key will give the name to the table in the game database.
	-- We are modifying the original database called 'Buildings' by the game created in content0.
	-- The in-game databases can be found in the content0\Init\Databases.content0.lua file.
        Buildings = {

		-- Specify our merging content, we loaded as TestBuildingsFile before. You can merge
		-- several databases here as long as they have the same structure. For now we just merge
		-- our single file.
	        tChildrenToMerge = {
			"TestBuildingsFile"
		}

        },
		
		
	-- Define the new entry here. This Key will give the name to the table in the game database.
	-- This time are creating a new database instead of modifying an existing one, so the entry
	-- will look a bit different.
	-- ExampleTestData is the name of table the game will create for us.
	ExampleTestData = {
		
		-- Specify Which one of the database files is to be considered the first one
		-- One to which other databases can merge to. We associated our custom fdb file 
		-- to the key: 'TestCustomDataFile'
		FirstChild = "TestCustomDataFile"


		-- Specify one or more Prepared statement collections to operate with
		-- this database. For the game to access the data in the fdb file, it needs a set of 
		-- prepared statements. This list of statements will be associated to the table
		-- internally by the game database
		tCollections = {"ExampleContentPackPSList"},			
			
		-- Additionally, we coul djust specific specific Prepared Statements to be assigned 
		-- to this database adding their names to the statements table.
		-- tStatements = { "testStatement "}
		
	}
		
    }
}
```

With this new config table in our database merging code, the game will load and fdb, assign it a table and associate the prepared statements with the database. But before we can use this new database, we need to create the prepared statement collection.

#### Adding a Prepared Statements collection

Prepared statements are 'predefined' SQL queries to interact with a database. It can support any number of arguments and operate with many different tables. The only difference to raw SQL queries is that they have been predefined, they have type constrains in their arguments and are less prone to fail because they are not build randomly. They are static and can't be modified. 

During this example we have added a database with a table called 'TestTable1', with columns 'Id', 'name' and 'value'. We need to create a collection of Prepared Statements based on the interactions we expect to have with this database. For this example we will have:
- A SQL Query to load all TestTable1 ID different values. It does not need arguments.
- A SQL Query to find an ID based on the Name. It will need one argument of type String.
- A SQL Query to find a Value based on an ID. It will need one argument of type Int.
- A SQL Query to update a value based on an ID. It will need two arguments, Int for the ID and string for the new value.

Cobra-tools treats PSCollections as XML file, and therefore they are easy to craft manually with any editor. Based on the previous list of SQL queries, we will create the ```ExampleContentPack\Init\ExampleContentPackPSList.pscollection``` file and edit with a text editor. Add the following content to it:

```xml
<PSCollection>
	<PreparedStatement name="GetAllIdFromTestTable1" sql="SELECT id FROM TestTable1;" />
	<PreparedStatement name="GetTestTable1IdFromName" sql="SELECT id from TestTable1 WHERE name=?1;">
		<ArgumentType>3</ArgumentType>
	</PreparedStatement>
	<PreparedStatement name="GetTestTable1ValueFromId" sql="SELECT value from TestTable1 WHERE id=?1;">
		<ArgumentType>0</ArgumentType>
	</PreparedStatement>
	<PreparedStatement name="SetTestTable1ValueForId" sql="UPDATE TestTable1 SET value=?2 WHERE id=?1;">
		<ArgumentType>0</ArgumentType>
		<ArgumentType>3</ArgumentType>
	</PreparedStatement>
</PSCollection>
```
Note: argument type 0 indicates an integer value, type 3 indicates a string value. The argumentstype are in order of creation, the first argumenttype belongs to the Prepared Statement parameter ?1, and so on.

We could add more SQL Queries to the pscollection as we need. Some in-game databases have more than 40 statements in their Prepared Statements collection, but for now as an example these will be enough.

At this point we can re-pack our Init.ovl and Main.ovl files and our content pack will load, modify the existing Buildings database and add a custom .fdb database to the game. All this is happening during the game database boostrap/initialization process. However; we are still unable to make use of our custom .fdb data. Our Lua injection is happening too early in the database merging process and at this point probably not all the game tables have been populated with their final data.


## Cobra engine database managers

To provide the game with support for the different data, content packs can inject custom database managers into the main game. Each one of these managers will be responsible for their data, whether it is in a .fdb file or a Lua table, or every other method available. The main game script will define a set of 'hardcoded' database managers it is expecting, however; additional database managers can be provided from a content pack. In this example we have added a custom .fdb file to the game, now it is time to provide the game with access to this information through a custom database manager. 

### Creating a database main loader

After the early initialization content mergning process, the game database will later look for content pack Lua database controllers through its pluggable system. Each content pack can define one or more database managers but initially it will look for a default one. It is time we go back to our Main content folder and create the ```ExampleContentPack\Main\database.ExampleContentPackluadatabase.lua``` file, with the following content:
```Lua
local global = _G
local table = global.table
local require = require
local ExampleContentPackLoadDatabases = module(...)

-- AddContentToCall is the hot-plug mechanism used by the game database to help content packs
-- attach their own database managers to the game.
ExampleContentPackLoadDatabases.AddContentToCall = function(_tContentToCall)

	-- We tell the database manager to load our custom database manager by its Lua name
	-- You can add as many as you want, ideally sepparating each manager for each content type you add
	table.insert(_tContentToCall, require("Database.ExampleContentDatabaseManager"))
end
```

With this file, the game database now Knows it needs to look for a file called: Database.ExampleContentDatabaseManager, so go ahead and create the ```ExampleContentPack\Main\Database.ExampleContentDatabaseManager.lua``` file, with the following content:
```Lua
-- This file is responsible of managing the data inside the TestCustomData.fdb and providing it to the game
local global = _G
local api = global.api
local pairs = pairs
local ipairs = ipairs
local type = type
local table = global.table
local tostring = global.tostring
local GameDatabase = require("Database.GameDatabase")
local ExampleContentDatabaseManager = module(...)

--
-- Initialisation functions. These functions are called during the initialisation process only
--

-- This method will be called when our manager gets initialized, early in the game launch after
-- all data has been merged for all the content packs. This method allows our manager to know
-- the database is getting initialized.
ExampleContentDatabaseManager.Init = function()
end

-- This table contains the list of functions our module wants to add to the game database.
TestDatabasePSCol.tDatabaseFunctions = {}

-- This method will be called when our manager gets initialized to inject custom functions 
-- in the game database. These functions will be available for the rest of the game Lua modules.
ExampleContentDatabaseManager.AddDatabaseFunctions = function(_tDatabaseFunctions)
  for sMethod,fnMethod in pairs(ExampleContentDatabaseManager.tDatabaseFunctions) do
    _tDatabaseFunctions[sMethod] = fnMethod
  end
end

-- This method will be called after our manager gets initialized, all Database and Player methods have 
-- been added to the main game databases.
ExampleContentDatabaseManager.Setup = function()
end


--
-- Database active functions. These functions are optional and can be called while our database manager is active.
--
-- Nothing included yet.


--
-- Deinitialisation functions. These functions are called during the shutdown or restart processes only
--

-- This method will be called when the game database is shutting down for reinitialisation. It is a soft Re-Init
-- of the database. We don't need to close or free resources if we don't want, but remember we have them open when
-- the game database calls our :Init() function again.
ExampleContentDatabaseManager.ShutdownForReInit= function()
end

-- This method will be called when the game database is shutting down and we need to close any 
-- or free any resource we have open. The module will be unloaded after.
ExampleContentDatabaseManager.Shutdown = function()
end

```

The file above is a good template for a database manager. Database manager can have more hooks used by the game but for our current purpose we will limit the template to what we need. This file will be loaded by the database manager and the different methods will get called in order of the template: Setup() first, then AddDatabaseFunctions(), then Init().

### Adding custom functions to the main game database.

It is time to add our custom database functions to the game. We initially decided we needed SQL queries to look up an ID based on a name, find a value based on an ID, and update an entry value based on an ID. We can just create three functions to provide this functionality through the game database.

Start with populating the TestDatabasePSCol.tDatabaseFunctions table in the ```ExampleContentPack\Main\Database.ExampleContentDatabaseManager.lua``` file with the following content:
```Lua
TestDatabasePSCol.tDatabaseFunctions = {

	-- This function will return all the Ids inside TestTable1 of TestCustomData.fdb
	GetAllTestDataIds = function()
		return TestDatabasePSCol._GetAllTestDataIds()
	end,
	-- This function will return the Id for a name inside TestTable1 of TestCustomData.fdb
	GetTestDataIdFromName = function(_sName)
		return TestDatabasePSCol._GetTestDataIdFromName(_sName)
	end,
	-- This function will return the vakye for an Id inside TestTable1 of TestCustomData.fdb
	GetTestDataValueFromId = function(_nId)
		return TestDatabasePSCol._GetTestDataValueFromId(_nId)
	end,
	SetTestDataValueFromId = function(_nId, _sValue)
		return TestDatabasePSCol._SetTestDataValueFromId(_nId, _sValue)
	end
}
```
Now, each one of these functions requires the real function to perform each custom database query through the prepared statements we added before. The following code requires the GameDatabase Lua component and performs SQL queries to the game database. Read each one to understand how to use the 
prepared statements in-game interface when interacting with a database.

We need to add another chunk of Lua code to the file, for code clarity at the bottom of it (after the :Shutdown() code).

```Lua
--
-- Custom Database API
--

TestDatabasePSCol._GetAllTestDataIds() = function
	local result = nil
	local database = global.api.database
	
	-- We called our database 'ExampleTestData' in the Databases.ExampleContentPack.Lua file
	-- We created a Prepared Statement called 'GetAllIdFromTestTable1'
 	local cPSInstance = database.GetPreparedStatementInstance("ExampleTestData", "GetAllIdFromTestTable1")
 	if cPSInstance ~= nil then
		database.BindComplete(cPSInstance)
		database.Step(cPSInstance)
		result = database.GetAllResults(cPSInstance, false)
	end

	return result
end

-- This function will search the database for rows with the name = _sName and return
-- the first match. _sName has to be a string.
TestDatabasePSCol._GetTestDataIdFromName  = function(_sName)
	local result = nil
	local database = global.api.database
	
	-- We called our database 'ExampleTestData' in the Databases.ExampleContentPack.Lua file
	-- We created a Prepared Statement called 'GetTestTable1IdFromName'
 	local cPSInstance = database.GetPreparedStatementInstance("ExampleTestData", "GetTestTable1IdFromName")
 	if cPSInstance ~= nil then
		database.BindParameter(cPSInstance, 1, _sName)
		database.BindComplete(cPSInstance)
		database.Step(cPSInstance)
		local tRows = database.GetAllResults(cPSInstance, false)
		result = tRows[1] or nil
	end

	return result
end

-- This function will search the database for rows with the Id = _sId and return
-- the first match. _sId has to be a number.
TestDatabasePSCol._GetTestDataValueFromId = function(_nId)
	local result = nil
	local database = global.api.database
	
	-- We called our database 'ExampleTestData' in the Databases.ExampleContentPack.Lua file
	-- We created a Prepared Statement called 'GetTestTable1ValueFromId'
 	local cPSInstance = database.GetPreparedStatementInstance("ExampleTestData", "GetTestTable1ValueFromId")
 	if cPSInstance ~= nil then
		database.BindParameter(cPSInstance, 1, _sId)
		database.BindComplete(cPSInstance)
		database.Step(cPSInstance)
		local tRows = database.GetAllResults(cPSInstance, false)
		result = tRows[1] or nil
	end

	return result
end

TestDatabasePSCol._SetTestDataValueFromId = function(_nId, _sValue)
	local result = nil
	local database = global.api.database
	
	-- Before we try to change the database we need to enable writing mode to it.
	-- By default all databases are Read-Only after they are being loaded and merged.
	database.SetReadOnly("ExampleTestData", false)

	-- We called our database 'ExampleTestData' in the Databases.ExampleContentPack.Lua file
	-- We created a Prepared Statement called 'SetTestTable1ValueForId'
 	local cPSInstance = database.GetPreparedStatementInstance("ExampleTestData", "SetTestTable1ValueForId")
 	if cPSInstance ~= nil then
		database.BindParameter(cPSInstance, 1, _sId)
		database.BindParameter(cPSInstance, 2, _sName)
		database.BindComplete(cPSInstance)
		database.Step(cPSInstance)
		local tRows = database.GetAllResults(cPSInstance, false)
		result = tRows[0] or nil
	end

	-- Before returning, lock the database again.
	database.SetReadOnly("ExampleTestData", true)

	return result
end

```

We have finished for now, re-pack the Init.ovl and Main.ovl files and try again. Despite it would appear nothing has changed, in reallity we have modified the game database API, with newly created functions provided by our own custom Database manager module.

Once our module has been initialised, our API methods will be added to the main game database, and any module can use them with the following code snippet:
```Lua

  local GameDatabase = require("Database.GameDatabase")
  local tIds = GameDatabase.GetAllTestDataIds()
  local tId  = GameDatabase.GetTestDataIdFromName("Name1")

```

## Modifying other content pack databases

We have seen before how to merge our custom content data into another content pack database. However due to the merging process, another content pack can overwrite our changes if it is loaded after our content pack. With the use of prepared statements it is possible to have access to other databases after the content merging process has been completed. 

Initially we modified the Buildings module increasing the power produced by the backup generator. We can do it again, but this time without needing any extra .fdb file.

First we need a custom Prepared Statement to modify the appropriate table. So we start by creating a new Prepared Statement collection called ```ExampleContentPack\Init\ExampleBuildingsPSList.pscollection``` file and editing with a text editor. Add the following content to it:

```xml
<PSCollection>
	<PreparedStatement name="SetPowerOutputForBuildingName" sql="UPDATE Power SET PowerOutput=?2 WHERE Building=?1;" />
		<ArgumentType>3</ArgumentType>
		<ArgumentType>0</ArgumentType>
	</PreparedStatement>
</PSCollection>
```

Now, back to our ```ExampleContentPack\Main\Database.ExampleContentDatabaseManager.lua```, we will modify our :Setup() to update the Buildings power after all the merging process has been completed. It should look like this:

```Lua
-- This method will be called after our manager gets initialized, all Database and Player methods have 
-- been added to the main game databases.
ExampleContentDatabaseManager.Setup = function()

	-- Get access to the game database interface
	local database = global.api.database
	
	-- Before we try to change the database we need to enable writing mode to it.
	-- By default all databases are Read-Only after they are being loaded and merged.
	database.SetReadOnly("Buildings", false)

	-- We need to bind our new Prepared Statement collection to the Buildings database before
	-- we can use any of its statements.
	local bSuccess = database.BindPreparedStatementCollection("Buildings", "ExampleBuildingsPSList")
	if bSuccess == 0 then return nil end

	-- We created a Prepared Statement called 'SetTestTable1ValueForId'
 	local cPSInstance = database.GetPreparedStatementInstance("Buildings", "SetPowerOutputForBuildingName")
 	if cPSInstance ~= nil then
		database.BindParameter(cPSInstance, 1, "PWR_Generator") -- first argument, string
		database.BindParameter(cPSInstance, 2, 123)             -- second argument, number
		database.BindComplete(cPSInstance)
		database.Step(cPSInstance)
		database.GetAllResults(cPSInstance, false)
	end

	-- Before returning, lock the database again.
	database.SetReadOnly("Buildings", true)

end
```

Now re-pack both, the Init.ovl and the Main.ovl file again, and the Backup Generator will always produce 123 units regardless the value in any of the Building databases loaded during the merging process. The same Prepared Statement can be used to modify other building power outputs, just need to run the query several times for the different values. Consider creating a function in the main Database controller to clean up and centralize your code.

We haven't finished with the game databases yet, but the next topic covers a completely different area of database controllers and therefore needs to be split from this tutorial.