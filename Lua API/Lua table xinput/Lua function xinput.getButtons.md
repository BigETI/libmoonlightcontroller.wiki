# *xinput.getButtons(controllerID)*
This function gets the buttons of a XInput device.

## Syntax
```Lua
buttons = xinput.getBatteryInformation(controllerID)
```

## Parameters
- controllerID : integer => Controller ID, starting from 1

## Return values
- buttons : integer => Buttons as bitset
  - [xinput.a](Lua%20field%20xinput.a)
  - [xinput.b](Lua%20field%20xinput.b)
  - [xinput.back](Lua%20field%20xinput.back)
  - [xinput.dPadDown](Lua%20field%20xinput.dPadDown)
  - [xinput.dPadLeft](Lua%20field%20xinput.dPadLeft)
  - [xinput.dPadRight](Lua%20field%20xinput.dPadRight)
  - [xinput.dPadUp](Lua%20field%20xinput.dPadUp)
  - [xinput.leftShoulder](Lua%20field%20xinput.leftShoulder)
  - [xinput.leftThumb](Lua%20field%20xinput.leftThumb)
  - [xinput.rightShoulder](Lua%20field%20xinput.rightShoulder)
  - [xinput.rightThumb](Lua%20field%20xinput.rightThumb)
  - [xinput.start](Lua%20field%20xinput.start)
  - [xinput.x](Lua%20field%20xinput.x)
  - [xinput.y](Lua%20field%20xinput.y)

## Example
```Lua
local buttonNames = {[xinput.a] = 'A', [xinput.b] = 'B', [xinput.back] = 'Back', [xinput.dPadDown] = 'D-Pad down', [xinput.dPadLeft] = 'D-Pad left', [xinput.dPadRight] = 'D-Pad right', [xinput.dPadUp] = 'D-Pad up', [xinput.leftShoulder] = 'Left shoulder', [xinput.leftThumb] = 'Left thumb', [xinput.rightShoulder] = 'Right shoulder', [xinput.rightThumb] = 'Right thumb', [xinput.start] = 'Start', [xinput.x] = 'X', [xinput.y] = 'Y'}
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local buttons = xinput.getButtons(i)
        print('Controller ' .. i .. ' buttons:')
        for button_value, button_name in pairs(buttonNames) do
            print('\t' .. button_name .. ': ' .. if (buttons & button_value) == button_value then 'Pressed' else 'Released' end)
        end
    end
end
```