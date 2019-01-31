# *MoonlightController::ELuaModuleLibraries_XInput*
This enumerator item represents the moonlight controller XInput Lua library.

## Returns
[MoonlightController::ELuaModuleLibraries](C++%20enumerator%20MoonlightController.ELuaModuleLibraries) => XInput Lua library

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_XInput);
lua_module.Execute();
lua_module.InvokeEvent("init");
```