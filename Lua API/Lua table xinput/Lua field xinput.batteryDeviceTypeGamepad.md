# *xinput.batteryDeviceTypeGamepad*
This field represents the battery device type of a XInput device.

## Syntax
```Lua
xinput.batteryDeviceTypeGamepad
```

# Value
0 : integer

## Example
```Lua
local batteryTypes = {[xinput.batteryTypeDisconnected] = 'Disconnected', [xinput.batteryTypeWired] = 'Wired', [xinput.batteryTypeAlkaline] = 'Alkaline', [xinput.batteryTypeNiMH] = 'Nickel metal hybrid', [xinput.batteryTypeUnknown] = 'Unknown'}
local batteryLevels = {[xinput.batteryLevelEmpty] = 'Empty', [xinput.batteryLevelLow] = 'Low', [xinput.batteryLevelMedium] = 'Medium', [xinput.batteryLevelFull] = 'Full'}
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeGamepad)
        print('Controller ' .. i .. ' gamepad:')
        print('\tBattery type: "' .. batteryTypes[battery_type] .. '"')
        print('\tBattery level: "' . batteryLevels[battery_level] .. '"')
    end
end
```