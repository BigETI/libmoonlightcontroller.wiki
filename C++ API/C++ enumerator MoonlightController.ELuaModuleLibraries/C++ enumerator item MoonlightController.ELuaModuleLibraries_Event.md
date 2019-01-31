# *MoonlightController::ELuaModuleLibraries_Event*
This enumerator item represents the moonlight controller event Lua library.

## Returns
[MoonlightController::ELuaModuleLibraries](C++%20enumerator%20MoonlightController.ELuaModuleLibraries) => Event Lua library

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_Event);
lua_module.Execute();
lua_module.InvokeEvent("init");
```