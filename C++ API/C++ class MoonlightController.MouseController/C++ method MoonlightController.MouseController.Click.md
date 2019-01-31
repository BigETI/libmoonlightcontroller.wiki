# *void MoonlightController::MouseController::Click(MoonlightController::EMouseButton button)*
This method emulates a mouse click.

## Syntax
```CPP
void MoonlightController::MouseController::Click(MoonlightController::EMouseButton button)
```

## Parameters
- button : [MoonlightController::EMouseButton](C++%20enumerator%20MoonlightController.EMouseButton) => Mouse button

## Example
```CPP
MoonlightController::MouseController mouse_controller;
mouse_controller.Click(MoonlightController::EMouseButton_Left);
```