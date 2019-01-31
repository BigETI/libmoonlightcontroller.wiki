# *xinput.batteryTypeNiMH*
This field represents the nickel metal hybrid battery type of a XInput device.

## Syntax
```Lua
xinput.batteryTypeNiMH
```

# Value
3 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeGamepad)
        print('Controller ' .. i .. ' gamepad uses nickel metal hybrid battery: ' .. if battery_type == xinput.batteryTypeNiMH then 'Yes' else 'No' end)
    end
end
```