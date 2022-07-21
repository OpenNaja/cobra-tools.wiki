Note: the functionality explained here requires [ACSE](https://opennaja.github.io/ACSE/) installed in the game to work.

## Introduction

Game managers are Lue files that when injected, can communicate and use existing game API, modify or add new functionality or even gameplay to a Cobra-Engine game. A game manager is similar to a Monobehaviour in Unity. It is a special class Lua file with different functions called by the Cobra engine on different steps of the game including initialization, shutdown, or every time a frame is being rendered.

Managers are not tied to entities, meaning there can be only one Manager instance running at any given time.

## Environments

Game managers run inside a game Environment. An Environment is a Lua context responsible for loading managers (could be in an specific order) and handles all the manager life cycle management. Environments are loaded by the running world script running the loaded world. In other words: there are multiple game environments, and managers need to opt-in to be loaded. A cobra engine usually has two main Environments (or World scripts):
- Start screen Environment: used during the main menu screen (globe screen on PZ, game selection UI in JWE, etc).
- Park environment: used during the actual playable game (a Zoo in PZ or an Island in JWE).

There could be additional game Environments (e.g. the Species Viewer mode in JWE2 uses a custom Environment). Each Environment will include a different set of Managers (e.g. a Park environment will need animal control managers, but not the main menu UI). Regardless the environment the Manager is loaded into, it usually perform the same steps and requires a very specific set of functions to interact with the game.

## Cobra game Manager anatomy

A game manager for Cobra engine can be templated as following:
```Lua
-----------------------------------------------------------------------
--/  @file    Managers.CustomManager.lua
--/  @author  Inaki
--/  @version 1.0
--/
--/  @brief  Boilerplate template for a park manager script
--/  @see    https://github.com/OpenNaja/ACSE
-----------------------------------------------------------------------
local global = _G
local api = global.api
local pairs = global.pairs
local require = global.require
local module = global.module
local Object = require("Common.object")
local Mutators = require("Environment.ModuleMutators")

--/ Main class definition
local CustomManager = module(..., Mutators.Manager())

--
-- @Brief Init function for this manager
-- @param _tProperties  a table with initialization data for all the managers.
-- @param _tEnvironment a reference to the current Environment 
--
-- The Init function is the first function of the manager being called by the game.
-- This function is used to initialize all the custom data required, however at this
-- stage the rest of the managers might not be available.
--
CustomManager.Init = function(self, _tProperties, _tEnvironment)
    api.debug.Trace("CustomManager:Init()")
end

--
-- @Brief Activate function for this manager
--
-- Activate is called after all the Managers of this environment have been initialised,
-- and it is safe to assume that access to the rest of the game managers is guaranteed to
-- work.
--
CustomManager.Activate = function(self)
    api.debug.Trace("CustomManager:Activate()")
end

--
-- @Brief Update function for this manager
--
-- Advance is called on every frame tick.
--
CustomManager.Advance = function(self, _nDeltaTime, _nUnscaledDeltaTime)
    --api.debug.Trace("CustomManager:Advance()")
end

--
-- @Brief Deactivate function for this manager
--
-- Deactivate is called when the world is shutting down or closing. Use this function
-- to perform any deinitialisation that still requires access to the current world data
-- or other Managers.
-- 
CustomManager.Deactivate = function(self)
    api.debug.Trace("CustomManager:Deactivate()")
end

--
-- @Brief Shutdown function for this manager
--
-- Shutdown is called when the current world is shutting down.
--
CustomManager.Shutdown = function(self)
    api.debug.Trace("CustomManager:Shutdown()")
end

--/ Validate class methods and interfaces, the game needs
--/ to validate the Manager conform to the module requirements.
Mutators.VerifyManagerModule(CustomManager)
```

Not all the Manager calls are required, in fact, none of them are required. You could have a Manager that only runs a piece of code on the Init() step of the world loading so you can just implement Init() and remove all the other functions. Regardless how simple your Manager is, it still needs to be validated as a Manager at the end by the Mutators object or it will not load.

## Manager interfaces

The basic Manager template showcased in the previous point is so simple, no other Manager in the game can interact with it, wich is appropriate for many cases. However, it is common for a Manager to allow other game areas to interact with it. Imagine your Manager has the ability to open or close a park (allowing guests to come in or not), you might want this action to be exposed to other Managers so they can just use it without having to implement it. Another good example is the Weather storm manager: it includes code to start/stop storms based on certain conditions, however it also allows other Managers to request a Storm starting or stopping at any given time. This functionality is achieved through Interfaces.

An interface is another script that defines what parts of a Manager will be exposed publicly to be used by other game Managers. An interface is only required if you want your Manager code to be exposed to other game elements.

Imagine the CameraShake manager from JWE2. This manager adds the ability to shake the camera (this Manager exists in JWE2) for close dinosaur stomps, weather events, etc... . The interface for this manager looks like this:
```Lua
-----------------------------------------------------------------------
--/  @file    Interfaces.ICameraShakeManager.lua
--/  @author  Frontier
--/
--/  @brief  Interface file for the CameraShake Manager 
--
local Mutators    = require("Common.mutators")
local Interface   = module(..., Mutators.Interface)
Interface.Methods = {
    "ShakeCamera", 
    "SetPeriodicShakeParams"
}
Mutators.VerifyInterfaceModule(Interface)
```

This interface is exporting two methods, called: **ShakeCamera** (to start the shaking action) and **SetPeriodicShakeParams** (to configure how the shaking will perform).

Creating the interface file is not the only thing required for a Manager to export functions to the game. The interface also needs to be defined in the Manager file:

```Lua
-----------------------------------------------------------------------
--/  @file    Managers.CameraShakeManager.lua
--/  @author  Frontier
--/
--/  @brief  Interface file for the CameraShake Manager 
--
local global = _G
local api = global.api
local pairs = pairs
local math = global.math
local table = require("Common.tableplus")
local Vector3 = require("Vector3")
local Object = require("Common.object")
local mathUtils = require("Common.MathUtils")
local Mutators = require("Environment.ModuleMutators")

-- Define our Manager class using a specific interface file
local CameraShakeManager = module(..., Mutators.Manager("Interfaces.ICameraShakeManager"))
-- Create the tAPI table with the exported functions
CameraShakeManager.tAPI = {
   "ShakeCamera", 
   "SetPeriodicShakeParams"
}
-- ... rest of the file follows
```

That is the difference between a Manager with and without and interfaces, the interface file needs to be specified on the module creation code. With this  parameter, during the validation of the Manager, the game will check that the two exposed functions: "ShakeCamera" and "SetPeriodicShakeParams" exist in the Manager class. In that file (Managers.CameraShakeManager.lua) you will find the following code:

```Lua
CameraShakeManager.ShakeCamera = function(self, _tParams)
-- ...
end

CameraShakeManager.SetPeriodicShakeParams = function(self, _tParams)
-- ...
end
```

To finalize this point, if we want to expose functions to other part of the game, we will need to create an interface. So, how do interfaces work when we want to *use* an existing Manager interface? Lets have a look at the following code:

```Lua
 



## Complex Manager initialisation
