# *xinput.batteryTypeAlkaline*
This field represents the alkaline battery type of a XInput device.

## Syntax
```Lua
xinput.batteryTypeAlkaline
```

# Value
2 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeGamepad)
        print('Controller ' .. i .. ' gamepad uses alkaline battery: ' .. if battery_type == xinput.batteryTypeAlkaline then 'Yes' else 'No' end)
    end
end
```