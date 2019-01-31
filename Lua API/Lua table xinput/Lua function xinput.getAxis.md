# *xinput.getAxis(controllerID, axis)*
This function gets the axis value from an axis.

## Syntax
```Lua
axisValue = xinput.getAxis(controllerID, axis)
```

## Parameters
- controllerID : integer => Controller ID, starting from 1
- axis : integer => Axis
  - [xinput.thumbLX](Lua%20field%20xinput.thumbLX) => Left thumb X axis
  - [xinput.thumbLY](Lua%20field%20xinput.thumbLY) => Left thumb Y axis
  - [xinput.thumbRX](Lua%20field%20xinput.thumbRX) => Right thumb X axis
  - [xinput.thumbRY](Lua%20field%20xinput.thumbRY) => Right thumb Y axis
  - [xinput.leftTrigger](Lua%20field%20xinput.leftTrigger) => Left trigger axis
  - [xinput.rightTrigger](Lua%20field%20xinput.rightTrigger) => Right trigger axis

## Return values
- axisValue : number => Axis value from -1.0 to 1.0

## Example
```Lua
local axisNames = {[xinput.thumbLX] = 'Left thumb X', [xinput.thumbLY] = 'Left thumb Y', [xinput.thumbRX] = 'Right thumb X', [xinput.thumbRY] = 'Right thumb Y', [xinput.leftTrigger] = 'Left trigger', [xinput.rightTrigger] = 'Right trigger'}
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        print('Controller ' .. i .. ':')
        for axis_key, axis_name in pairs(axisNames) do
            print('\t\t' .. axis_name .. ': ' .. xinput.getAxis(i, axis_key))
        end
    end
end
```