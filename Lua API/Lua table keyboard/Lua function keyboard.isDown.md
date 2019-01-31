# *keyboard.isDown(keyCode)*
This function checks if a keyboard key is pressed.

## Syntax
```Lua
isDown = keyboard.isDown(keyCode)
```

## Parameters
- keyCode : integer => Keyboard key code

## Return values
- isDown : boolean => Is keyboard key down

## Example
```Lua
print('Return key is pressed down: ' .. if keyboard.isDown(13) then 'Yes' else 'No' end)
```