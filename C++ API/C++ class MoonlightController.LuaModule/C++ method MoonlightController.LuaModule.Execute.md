# *void MoonlightController::LuaModule::Execute()*
This method executes the Lua module.

## Syntax
```CPP
void MoonlightController::LuaModule::Execute()
```

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_All);
lua_module.Execute();
```