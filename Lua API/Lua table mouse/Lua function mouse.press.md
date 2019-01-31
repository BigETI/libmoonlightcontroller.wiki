# *mouse.press(button, down)*
This function emulates a mouse button press.

## Syntax
```Lua
mouse.press(button, down)
```

## Parameters
- button : integer => Mouse button
  - [mouse.left](Lua%20field%20mouse.left) => Left mouse button
  - [mouse.right](Lua%20field%20mouse.right) => Right mouse button
  - [mouse.middle](Lua%20field%20mouse.middle) => Middle mouse button
- down : boolean => Press mouse button down

## Example
```Lua
-- Presses the left mouse button down
mouse.press(mouse.left, true)
```