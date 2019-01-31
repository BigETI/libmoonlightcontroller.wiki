# *MoonlightController::LuaModule::LuaModule(const std::string & source, bool isFile, MoonlightController::ELuaModuleLibraries libraries)*
This constructor constructs a Lua module object.

## Syntax
```CPP
MoonlightController::LuaModule::LuaModule(const std::string & source, bool isFile, MoonlightController::ELuaModuleLibraries libraries)
```

## Parameters
- source : const std::string & => Source code or path to source code
- isFile : bool => Is source file path
- libraries : MoonlightController::ELuaModuleLibraries => Lua libraries

## Example
```CPP
MoonlightController::LuaModule lua_module("./test.lua", true, MoonlightController::ELuaModuleLibraries_All);
lua_module.Execute();
lua_module.InvokeEvent("init");
```