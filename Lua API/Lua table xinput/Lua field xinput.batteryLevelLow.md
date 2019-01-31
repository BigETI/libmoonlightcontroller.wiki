# *xinput.batteryLevelLow*
This field represents a low battery in a XInput device.

## Syntax
```Lua
xinput.batteryLevelLow
```

# Value
1 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeHeadset)
        print('Controller ' .. i .. ' battery is low: ' .. if battery_level == xinput.batteryLevelLow then 'Yes' else 'No' end)
    end
end
```