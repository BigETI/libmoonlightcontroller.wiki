# *void MoonlightController::LuaModule::InvokeEvent(const std::string & eventName)*
This method invokes an event in the Lua module.

## Syntax
```CPP
void MoonlightController::LuaModule::InvokeEvent(const std::string & eventName)
```

## Parameters
- eventName : const std::string & => Event name

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_All);
lua_module.Execute();
lua_module.InvokeEvent("init");
```