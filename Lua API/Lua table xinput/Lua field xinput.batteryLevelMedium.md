# *xinput.batteryLevelMedium*
This field represents a medium battery in a XInput device.

## Syntax
```Lua
xinput.batteryLevelMedium
```

# Value
2 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeHeadset)
        print('Controller ' .. i .. ' battery is medium: ' .. if battery_level == xinput.batteryLevelMedium then 'Yes' else 'No' end)
    end
end
```