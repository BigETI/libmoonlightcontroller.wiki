# *MoonlightController::ELuaModuleLibraries_Keyboard*
This enumerator item represents the moonlight controller keyboard Lua library.

## Returns
[MoonlightController::ELuaModuleLibraries](C++%20enumerator%20MoonlightController.ELuaModuleLibraries) => Keyboard Lua library

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_Keyboard);
lua_module.Execute();
lua_module.InvokeEvent("init");
```