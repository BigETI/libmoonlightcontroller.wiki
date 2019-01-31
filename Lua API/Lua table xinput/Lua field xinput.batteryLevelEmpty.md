# *xinput.batteryLevelEmpty*
This field represents an empty battery in a XInput device.

## Syntax
```Lua
xinput.batteryLevelEmpty
```

# Value
0 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeHeadset)
        print('Controller ' .. i .. ' battery is empty: ' .. if battery_level == xinput.batteryLevelEmpty then 'Yes' else 'No' end)
    end
end
```