# *MoonlightController::LuaModule::LuaModule(const std::string & source, bool isFile, MoonlightController::ELuaModuleLibraries libraries)*
This destructor destructs a Lua module object.

## Syntax
```CPP
MoonlightController::LuaModule::~LuaModule()
```

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_All);
lua_module.Execute();
lua_module.InvokeEvent("init");
```