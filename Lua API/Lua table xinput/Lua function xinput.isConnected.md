# *xinput.isConnected(controllerID)*
This functions checks if a XInput device is connected.

## Syntax
```Lua
isConnected = xinput.isConnected(controllerID)
```

## Parameters
- controllerID : integer => Controller ID, starting from 1

## Return values
- isConnected : boolean => "true" if XInput device is connected, otherwise "false"

## Example
```Lua
for i=1, xinput.maxControllers do
    print('Controller ' .. i .. ': ' .. if xinput.isConnected(i) then 'Connected' else 'Disconnected' end)
end
```