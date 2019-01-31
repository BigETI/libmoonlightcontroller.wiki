# *bool MoonlightController::LuaModule::IsActive()*
This method checks if the Lua module is active.

## Syntax
```CPP
bool MoonlightController::LuaModule::IsActive()
```

## Returns
bool => "true" if Lua module is active, otherwise "false"

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_All);
lua_module.Execute();
lua_module.InvokeEvent("init");
std::cout << "Lua module is active: " << (lua_module.IsActive() ? "Yes" : "No") << std::endl;
```