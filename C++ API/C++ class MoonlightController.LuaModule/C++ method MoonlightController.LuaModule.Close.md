# *void MoonlightController::LuaModule::Close()*
This method closes the Lua module.

## Syntax
```CPP
void MoonlightController::LuaModule::Close()
```

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_All);
lua_module.Close();
```