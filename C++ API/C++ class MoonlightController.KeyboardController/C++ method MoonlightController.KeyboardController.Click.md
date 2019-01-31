# *void MoonlightController::KeyboardController::Click(int keyCode)*
This method emulates a keyboard button click.

## Syntax
```CPP
void MoonlightController::KeyboardController::Click(int keyCode)
```

## Parameters
- keyCode : int => Keyboard key code

## Example
```CPP
MoonlightController::KeyboardController keyboard_controller;
keyboard_controller.Click(0xD);
```