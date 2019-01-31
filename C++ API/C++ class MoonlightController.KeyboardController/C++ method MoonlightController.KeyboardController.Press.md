# *void MoonlightController::KeyboardController::Press(int keyCode, bool down)*
This method emulates a keyboard key press.

## Syntax
```CPP
void MoonlightController::KeyboardController::Press(int keyCode, bool down)
```

## Parameters
- keyCode : int => Keyboard key code
- down : bool => Press keyboard key down

## Example
```CPP
MoonlightController::KeyboardController keyboard_controller;
keyboard_controller.Press(0xD, true);
```