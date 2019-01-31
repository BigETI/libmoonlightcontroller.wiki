# *mouse.getPosition()*
This function gets the position of the mouse cursor in pixels.

## Prototype
```Lua
x, y = mouse.getPosition()
```

## Returns
- x : integer => Mouse position X in pixels
- y : integer => Mouse position Y in pixels

## Example
```Lua
local x, y = mouse.getPosition()
print('Mouse position: x: ' .. x .. ' and y: ' .. y)
```