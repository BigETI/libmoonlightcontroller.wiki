# *xinput.deviceSubTypeWheel*
This field represents a wheel device sub-type of a XInput device.

## Syntax
```Lua
xinput.deviceSubTypeWheel
```

# Value
2 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local device_type, device_sub_type, device_features, buttons, left_trigger, right_trigger, thumb_lx, thumb_ly, thumb_rx, thumb_ry, left_motor, right_motor = xinput.getCapabilities(i)
        print('Controller ' .. i .. ' is a wheel: ' .. if device_sub_type == xinput.deviceSubTypeWheel then 'Yes' else 'No' end)
    end
end
```