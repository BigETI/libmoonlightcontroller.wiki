# *MoonlightController::Position & MoonlightController::Position::operator = (const MoonlightController::Position & position)*
This operator assigns position data to the position object.

## Syntax
```CPP
MoonlightController::Position & MoonlightController::Position::operator = (const MoonlightController::Position & position)
```

## Parameters
- position : const [MoonlightController::Position](C++%20class%20MoonlightController.Position) & => Position

## Returns
[MoonlightController::Position](C++%20class%20MoonlightController.Position) & => This object

## Example
```CPP
MoonlightController::Position position_a(10, 20);
MoonlightController::Position position_b = position_a;
```