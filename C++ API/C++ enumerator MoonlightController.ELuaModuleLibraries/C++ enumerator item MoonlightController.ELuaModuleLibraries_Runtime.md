# *MoonlightController::ELuaModuleLibraries_Runtime*
This enumerator item represents the moonlight controller runtime Lua library.

## Returns
[MoonlightController::ELuaModuleLibraries](C++%20enumerator%20MoonlightController.ELuaModuleLibraries) => Runtime Lua library

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_Runtime);
lua_module.Execute();
lua_module.InvokeEvent("init");
```