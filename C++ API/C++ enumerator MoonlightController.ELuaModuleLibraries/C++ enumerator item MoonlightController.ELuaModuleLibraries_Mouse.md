# *MoonlightController::ELuaModuleLibraries_Mouse*
This enumerator item represents the moonlight controller mouse Lua library.

## Returns
[MoonlightController::ELuaModuleLibraries](C++%20enumerator%20MoonlightController.ELuaModuleLibraries) => Mouse Lua library

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_Mouse);
lua_module.Execute();
lua_module.InvokeEvent("init");
```