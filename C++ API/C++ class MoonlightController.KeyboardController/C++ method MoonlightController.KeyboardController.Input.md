# *void MoonlightController::KeyboardController::Input(const std::string & input)*
This method emulates keyboard text input.

## Syntax
```CPP
void MoonlightController::KeyboardController::Input(const std::string & input)
```

## Parameters
- input : std::string => Keyboard text input

## Example
```CPP
MoonlightController::KeyboardController keyboard_controller;
keyboard_controller.Input("Hello world!");
```