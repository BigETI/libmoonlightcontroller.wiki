# *void MoonlightController::MouseController::Press(MoonlightController::EMouseButton button, bool down)*
This method emulates a mouse button press.

## Syntax
```CPP
void MoonlightController::MouseController::Press(MoonlightController::EMouseButton button, bool down)
```

## Parameters
- button : [MoonlightController::EMouseButton](C++%20enumerator%20MoonlightController.EMouseButton) => Mouse button
- down : bool => Press mouse button down

## Example
```CPP
MoonlightController::MouseController mouse_controller;
mouse_controller.Press(MoonlightController::EMouseButton_Left, true);
```