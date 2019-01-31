# *xinput.batteryTypeWired*
This field represents the nickel metal hybrid battery type of a XInput device.

## Syntax
```Lua
xinput.batteryTypeWired
```

# Value
1 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeGamepad)
        print('Controller ' .. i .. ' gamepad is wired: ' .. if battery_type == xinput.batteryTypeWired then 'Yes' else 'No' end)
    end
end
```