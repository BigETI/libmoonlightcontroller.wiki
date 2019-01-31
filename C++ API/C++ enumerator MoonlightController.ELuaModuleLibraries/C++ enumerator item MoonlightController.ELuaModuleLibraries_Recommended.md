# *MoonlightController::ELuaModuleLibraries_Recommended*
This enumerator item represents all recommended Lua libraries.

## Returns
[MoonlightController::ELuaModuleLibraries](C++%20enumerator%20MoonlightController.ELuaModuleLibraries) => All recommended Lua libraries

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_Recommended);
lua_module.Execute();
lua_module.InvokeEvent("init");
```