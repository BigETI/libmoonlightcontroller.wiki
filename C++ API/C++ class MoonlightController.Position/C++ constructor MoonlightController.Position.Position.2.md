# *MoonlightController::Position::Position(const MoonlightController::Position & position)*
This constructor constructs a position object

## Syntax
```CPP
MoonlightController::Position::Position(const MoonlightController::Position & position)
```

## Parameters
- position : const [MoonlightController::Position](C++%20class%20MoonlightController.Position) & => Position

## Example
```CPP
MoonlightController::Position position_a(10, 20);
MoonlightController::Position position_b(position_a);
```