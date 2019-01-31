# *bool MoonlightController::MouseController::IsDown(MoonlightController::EMouseButton button)*

## Syntax
```CPP
bool MoonlightController::MouseController::IsDown(MoonlightController::EMouseButton button)
```

## Parameters
- button : [MoonlightController::EMouseButton](C++%20enumerator%20MoonlightController.EMouseButton) => Mouse button

## Returns
bool => "true" if mouse buton is being pressed down, otherwise "false"

## Example
```CPP
MoonlightController::MouseController mouse_controller;
std::cout << "Left mouse button is being pressed down: " << (mouse_controller.IsDown(MoonlightController::EMouseButton_Left) ? "Yes" : "No") << std::endl;
```