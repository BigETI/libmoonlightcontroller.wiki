# *xinput.batteryTypeDisconnected*
This field represents the alkaline battery type of a XInput device.

## Syntax
```Lua
xinput.batteryTypeDisconnected
```

# Value
2 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeGamepad)
        print('Controller ' .. i .. ' gamepad battery is disconnected: ' .. if battery_type == xinput.batteryTypeDisconnected then 'Yes' else 'No' end)
    end
end
```