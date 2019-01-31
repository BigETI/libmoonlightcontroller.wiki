# *xinput.getBatteryInformation(controllerID, batteryDeviceType)*
This function gets the battery information of a XInput device.

## Syntax
```Lua
batteryType, batteryLevel = xinput.getBatteryInformation(controllerID, batteryDeviceType)
```

## Parameters
- controllerID : integer => Controller ID, starting from 1
- batteryDeviceType : integer => Battery device type
  - [xinput.batteryDeviceTypeGamepad](Lua%20field%20xinput.batteryDeviceTypeGamepad)
  - [xinput.batteryDeviceTypeHeadset](Lua%20field%20xinput.batteryDeviceTypeHeadset)

## Return values
- batteryType : integer => Battery type
  - [xinput.batteryTypeDisconnected](Lua%20field%20xinput.batteryTypeDisconnected)
  - [xinput.batteryTypeWired](Lua%20field%20xinput.batteryTypeWired)
  - [xinput.batteryTypeAlkaline](Lua%20field%20xinput.batteryTypeAlkaline)
  - [xinput.batteryTypeNiMH](Lua%20field%20xinput.batteryTypeNiMH)
  - [xinput.batteryTypeUnknown](Lua%20field%20xinput.batteryTypeUnknown)
- batteryLevel : integer => Battery level
  - [xinput.batteryLevelEmpty](Lua%20field%20xinput.batteryLevelEmpty)
  - [xinput.batteryLevelLow](Lua%20field%20xinput.batteryLevelLow)
  - [xinput.batteryLevelMedium](Lua%20field%20xinput.batteryLevelMedium)
  - [xinput.batteryLevelFull](Lua%20field%20xinput.batteryLevelFull)

## Example
```Lua
local batteryTypes = {[xinput.batteryTypeDisconnected] = 'Disconnected', [xinput.batteryTypeWired] = 'Wired', [xinput.batteryTypeAlkaline] = 'Alkaline', [xinput.batteryTypeNiMH] = 'Nickel metal hybrid', [xinput.batteryTypeUnknown] = 'Unknown'}
local batteryLevels = {[xinput.batteryLevelEmpty] = 'Empty', [xinput.batteryLevelLow] = 'Low', [xinput.batteryLevelMedium] = 'Medium', [xinput.batteryLevelFull] = 'Full'}
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local gamepad_battery_type, gamepad_battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeGamepad)
        local headset_battery_type, headset_battery_level = xinput.getBatteryInformation(i, xinput.batteryDeviceTypeHeadset)
        print('Controller ' .. i .. ':')
        print('\tGamepad: "')
        print('\t\tBattery type: "' .. batteryTypes[gamepad_battery_type] .. '"')
        print('\t\tBattery level: "' . batteryLevels[gamepad_battery_level] .. '"')
        print('\tHeadset: "')
        print('\t\tBattery type: "' .. batteryTypes[headset_battery_type] .. '"')
        print('\t\tBattery level: "' . batteryLevels[headset_battery_level] .. '"')
    end
end
```