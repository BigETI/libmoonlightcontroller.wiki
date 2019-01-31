# *xinput.batteryTypeUnknown*
This field represents the nickel metal hybrid battery type of a XInput device.

## Syntax
```Lua
xinput.batteryTypeUnknown
```

# Value
255 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeGamepad)
        print('Controller ' .. i .. ' gamepad uses an unknown battery type: ' .. if battery_type == xinput.batteryTypeUnknown then 'Yes' else 'No' end)
    end
end
```