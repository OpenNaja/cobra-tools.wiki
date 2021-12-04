Note: the functionality explained here requires [ACSE](https://opennaja.github.io/ACSE/) installed in the game to work.

## Introduction

When developing a Mod, it is important to have several facilities that can assist you to trigger certain events, execute certain code or being able to tweak a few parameters without having to build the Mod and launch the game again, or reaching certain gampleay situation for the events to happen the natural way. For this Cobra engine uses two different features in development that we have reintroduced through ACSE: Tweakables and Shell Commands.

## Tweakable variables

Tweakable variables (from now on Tweakables) is a method to define a variable for your Mod that can be altered with ACSE debug functions. ACSE will register all the tweakables created by any Manager, Component or database, and exposed them through the ACSE Debug UI. They can later be list and modified from the Debug console with the 'ListTweakables' and 'SetTweakable' commands.

### Creating a tweakable variable.
Tweakables can have different types, and currently ACSE supports: Integer, Float and Boolean. These are some examples of how to define tweakable variables:

```Lua
local f_MyFloatValue1 = api.debug.CreateDebugTweakable( api.debug.Tweakable_Float, "Testing.variables.floatvalue1", 60, 0.5, 1000, 1)
local b_MyBoolValue1  = api.debug.CreateDebugTweakable( api.debug.Tweakable_Bool, "Testing.variables.Boolean1", true)
local i_MyIntValue1   = api.debug.CreateDebugTweakable( api.debug.Tweakable_Int32, "Testing.OtherCategory.Intval1", 1, 1, 100, 1)
```
The arguments to create a tweakable are:
- Type: any of Tweakable_Float, Tweakable_Bool, Tweakable_Int32, Tweakable_UInt32, Tweakable_Int64, Tweakable_UInt64, Tweakable_fVector1
- Name: whatever string name you want to use, it is better to use a clear name based on the variable functionality.
- Default value: (must be in the type of the tweakable) a float, boolean, etc.
- Minimum value: minimum value of this variable
- Maximum value: maximum value of this variable
- Step value: Step value (to move between minimum and maximum value).

CreateDebugTweakable will create a global variable object and will return that object from the call. When attempting to create an already existing tweakable, the function will return the existing one.

### Accessing a tweakable variable

To read or write the value from a tweakable all you need to do is call any of the functions:
- GetValue() will return the current value casted to the tweakable type.
- SetValue(value) will store a new value. Needs to be casted to the right type.

So, following with our previous examples, valid ways to access the tweakables we just created are:

```Lua

  api.debug.Trace(" The value of f_MyFloatValue1 is " .. tostring( f_MyFloatValue1:GetValue() ))

  local int = 10 + i_MyIntValue1:GetValue()

  if b_MyBoolValue1:GetValue() == true then b_MyBoolValue1:SetValue(false)

```
You are just free to use them in your code as normal variables. The only difference is that they are global and can be modified from outside your code, for example through the ACSEDebug console. Example of the commands to modify these tweakables are:

```
 SetTweakable Testing.OtherCategory.Intval1 15
 SetTweakable Testing.variables.floatvalue1 6.5
 Testing.variables.Boolean1 false
```

## Shell commands

Shell commands are predefined functions that allow to execute certain actions on demand. There are some default commands introduced by ACSE, but since these actions are game-dependant usually they are provided from external mods. Examples of these commands (and how specific they are) for Jurassice World Evolution 2 include spawning a custom dinosaur, starting/stopping a storm, or loading an island save file. Other commands could be generic enough to work on all games, including a command to retrieve the localized version of a string, or to list all the loaded prefabs by the engine.

SetTweakable is another shell command that is provided by ACSE itself, allowing the modification of any tweakable variable. Some commands will have/need arguments to operate, and some of these arguments may be optional. Arguments are defined by type, for example {uint32} or {float}, and to make them optional they will be surounded by brackets [{string}].

This is a list of existing commands as a sample:



 
