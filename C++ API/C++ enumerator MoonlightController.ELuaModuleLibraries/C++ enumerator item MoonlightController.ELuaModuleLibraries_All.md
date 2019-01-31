# *MoonlightController::ELuaModuleLibraries_All*
This enumerator item represents all Lua libraries.

## Returns
[MoonlightController::ELuaModuleLibraries](C++%20enumerator%20MoonlightController.ELuaModuleLibraries) => All Lua libraries

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_All);
lua_module.Execute();
lua_module.InvokeEvent("init");
```