# *bool MoonlightController::KeyboardController::IsDown(int keyCode)*
This method emulates a keyboard key press.

## Syntax
```CPP
bool MoonlightController::KeyboardController::IsDown(int keyCode)
```

## Parameters
- keyCode : int => Keyboard key code

## Returns
bool => Is keyboard key down

## Example
```CPP
MoonlightController::KeyboardController keyboard_controller;
std::cout << "Return key is pressed down: " << (keyboard_controller.IsDown(0xD) ? "Yes" : "No") << std::endl;
```