# *MoonlightController::Position & MoonlightController::MouseController::GetPosition(MoonlightController::Position & position)*
This method gets the current mouse position in pixels.

## Syntax
```CPP
MoonlightController::Position & MoonlightController::MouseController::GetPosition(MoonlightController::Position & position)
```

## Parameters
- position : [MoonlightController::Position](C++%20class%20MoonlightController.Position) & => Mouse position output

## Returns
[MoonlightController::Position](C++%20class%20MoonlightController.Position) & => Mouse position

## Example
```CPP
MoonlightController::MouseController mouse_controller;
MoonlightController::Position position;
mouse_controller.GetPosition(position);
std::cout << "Mouse position: x: " << position.x << " and y: " << position.y << std::endl;
```