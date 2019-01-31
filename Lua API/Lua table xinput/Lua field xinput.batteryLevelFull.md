# *xinput.batteryLevelFull*
This field represents a full battery in a XInput device.

## Syntax
```Lua
xinput.batteryLevelFull
```

# Value
3 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeHeadset)
        print('Controller ' .. i .. ' battery is full: ' .. if battery_level == xinput.batteryLevelFull then 'Yes' else 'No' end)
    end
end
```