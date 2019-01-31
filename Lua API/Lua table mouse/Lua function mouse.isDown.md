# *mouse.isDown(button)*
This function tells whether a mouse button is down or not.

## Syntax
```Lua
isDown = mouse.isDown(button)
```

## Parameters
- button : integer => Mouse button
  - [mouse.left](Lua%20field%20mouse.left) => Left mouse button
  - [mouse.right](Lua%20field%20mouse.right) => Right mouse button
  - [mouse.middle](Lua%20field%20mouse.middle) => Middle mouse button

## Returns
- isDown : boolean => "true" if button is down, otherwise "false"

## Example
```Lua
print('Left mouse button is being pressed down: ' .. if mouse.isDown(mouse.left) then 'Yes' else 'No' end)
```