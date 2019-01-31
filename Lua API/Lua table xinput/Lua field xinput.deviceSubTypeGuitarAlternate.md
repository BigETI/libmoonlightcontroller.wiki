# *xinput.deviceSubTypeGuitarAlternate*
This field represents a guitar device sub-type of a XInput device.

## Syntax
```Lua
xinput.deviceSubTypeGuitarAlternate
```

# Value
7 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local device_type, device_sub_type, device_features, buttons, left_trigger, right_trigger, thumb_lx, thumb_ly, thumb_rx, thumb_ry, left_motor, right_motor = xinput.getCapabilities(i)
        print('Controller ' .. i .. ' is an alternate guitar: ' .. if device_sub_type == xinput.deviceSubTypeGuitarAlternate then 'Yes' else 'No' end)
    end
end
```