# *xinput.batteryDeviceTypeHeadset*
This field represents the headset device type of a XInput device.

## Syntax
```Lua
xinput.batteryDeviceTypeHeadset
```

# Value
1 : integer

## Example
```Lua
local batteryTypes = {[xinput.batteryTypeDisconnected] = 'Disconnected', [xinput.batteryTypeWired] = 'Wired', [xinput.batteryTypeAlkaline] = 'Alkaline', [xinput.batteryTypeNiMH] = 'Nickel metal hybrid', [xinput.batteryTypeUnknown] = 'Unknown'}
local batteryLevels = {[xinput.batteryLevelEmpty] = 'Empty', [xinput.batteryLevelLow] = 'Low', [xinput.batteryLevelMedium] = 'Medium', [xinput.batteryLevelFull] = 'Full'}
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local battery_type, battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeHeadset)
        print('Controller ' .. i .. ' headset:')
        print('\tBattery type: "' .. batteryTypes[battery_type] .. '"')
        print('\tBattery level: "' . batteryLevels[battery_level] .. '"')
    end
end
```