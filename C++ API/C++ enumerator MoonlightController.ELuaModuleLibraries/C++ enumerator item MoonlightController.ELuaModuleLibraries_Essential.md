# *MoonlightController::ELuaModuleLibraries_Essential*
This enumerator item represents essential Lua libraries.

## Returns
[MoonlightController::ELuaModuleLibraries](C++%20enumerator%20MoonlightController.ELuaModuleLibraries) => Essential Lua libraries

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_Essential);
lua_module.Execute();
lua_module.InvokeEvent("init");
```