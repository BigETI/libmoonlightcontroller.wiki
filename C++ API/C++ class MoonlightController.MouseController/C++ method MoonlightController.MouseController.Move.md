# *void MoonlightController::MouseController::Move(int x, int y)*
This method moves the mouse cursor relative to its current position in pixels.

## Syntax
```CPP
void MoonlightController::MouseController::Move(int x, int y)
```

## Parameters
- x : int => Relative mouse position X in pixels
- y : int => Relative mouse position Y in pixels

## Example
```CPP
MoonlightController::MouseController mouse_controller;
mouse_controller.Move(10, 20);
```