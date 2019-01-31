# *xinput.getCapabilities(controllerID)*
This functions gets the capabilites of a XInput device.

## Syntax
```Lua
deviceType, deviceSubType, deviceFeatures, buttons, leftTrigger, rightTrigger, thumbLX, thumbLY, thumbRX, thumbRY, leftMotor, rightMotor = xinput.getCapabilities(controllerID)
```

## Parameters
- controllerID : integer => Controller ID, starting from 1

## Return values
- deviceType : integer => Device type
  - [xinput.deviceTypeGamepad](Lua%20field%20xinput.deviceTypeGamepad)
- deviceSubType : integer => Device sub-type
  - [xinput.deviceSubTypeUnknown](Lua%20field%20xinput.deviceSubTypeUnknown)
  - [xinput.deviceSubTypeGamepad](Lua%20field%20xinput.deviceSubTypeGamepad)
  - [xinput.deviceSubTypeWheel](Lua%20field%20xinput.deviceSubTypeWheel)
  - [xinput.deviceSubTypeArcadeStick](Lua%20field%20xinput.deviceSubTypeArcadeStick)
  - [xinput.deviceSubTypeFlightStick](Lua%20field%20xinput.deviceSubTypeFlightStick)
  - [xinput.deviceSubTypeDancePad](Lua%20field%20xinput.deviceSubTypeDancePad)
  - [xinput.deviceSubTypeGuitar](Lua%20field%20xinput.deviceSubTypeGuitar)
  - [xinput.deviceSubTypeGuitarAlternate](Lua%20field%20xinput.deviceSubTypeGuitarAlternate)
  - [xinput.deviceSubTypeGuitarBass](Lua%20field%20xinput.deviceSubTypeGuitarBass)
  - [xinput.deviceSubTypeDrumKit](Lua%20field%20xinput.deviceSubTypeDrumKit)
  - [xinput.deviceSubTypeArcadePad](Lua%20field%20xinput.deviceSubTypeArcadePad)
- deviceFeatures : integer => Device features as bitset
  - [xinput.deviceFeatureFFBSupported](Lua%20field%20xinput.deviceFeatureFFBSupported)
  - [xinput.deviceFeatureWireless](Lua%20field%20xinput.deviceFeatureWireless)
  - [xinput.deviceFeatureVoiceSupported](Lua%20field%20xinput.deviceFeatureVoiceSupported)
  - [xinput.deviceFeaturePMDSupported](Lua%20field%20xinput.deviceFeaturePMDSupported)
  - [xinput.deviceFeatureNoNavigation](Lua%20field%20xinput.deviceFeatureNoNavigation)
- buttons : integer => Buttons
  - [xinput.a](Lua%20field%20xinput.a)
  - [xinput.b](Lua%20field%20xinput.b)
  - [xinput.back](Lua%20field%20xinput.back)
  - [xinput.dPadDown](Lua%20field%20xinput.dPadDown)
  - [xinput.dPadLeft](Lua%20field%20xinput.dPadLeft)
  - [xinput.dPadRight](Lua%20field%20xinput.dPadRight)
  - [xinput.dPadUp](Lua%20field%20xinput.dPadUp)
  - [xinput.leftShoulder](Lua%20field%20xinput.leftShoulder)
  - [xinput.leftThumb](Lua%20field%20xinput.leftThumb)
  - [xinput.rightShoulder](Lua%20field%20xinput.rightShoulder)
  - [xinput.rightThumb](Lua%20field%20xinput.rightThumb)
  - [xinput.start](Lua%20field%20xinput.start)
  - [xinput.x](Lua%20field%20xinput.x)
  - [xinput.y](Lua%20field%20xinput.y)
- leftTrigger : number => Left trigger from 0.0 to 1.0
- rightTrigger : number => Right trigger from 0.0 to 1.0
- thumbLX : number => Left thumb X from -1.0 to 1.0
- thumbLY : number => Left thumb Y from -1.0 to 1.0
- thumbRX : number => Right thumb X from -1.0 to 1.0
- thumbRY : number => Right thumb Y from -1.0 to 1.0
- leftMotor : number => Left motor from 0.0 to 1.0
- rightMotor : number => Right motor from 0.0 to 1.0

## Example
```Lua
local deviceTypes = {[xinput.deviceTypeGamepad] = 'Gamepad'}
local deviceSubTypes = {[xinput.deviceSubTypeUnknown] = 'Unknown', [xinput.deviceSubTypeGamepad] = 'Gamepad', [xinput.deviceSubTypeWheel] = 'Wheel', [xinput.deviceSubTypeArcadeStick] = 'Arcade stick', [xinput.deviceSubTypeFlightStick] = 'Flight stick', [xinput.deviceSubTypeDancePad] = 'Dance pad', [xinput.deviceSubTypeGuitar] = 'Guitar', [xinput.deviceSubTypeGuitarAlternate] = 'Guitar alternate', [xinput.deviceSubTypeGuitarBass] = 'Guitar bass', [xinput.deviceSubTypeDrumKit] = 'Drum kit', [xinput.deviceSubTypeArcadePad] = 'Arcade pad'}
local buttonNames = {[xinput.a] = 'A', [xinput.b] = 'B', [xinput.back] = 'Back', [xinput.dPadDown] = 'D-Pad down', [xinput.dPadLeft] = 'D-Pad left', [xinput.dPadRight] = 'D-Pad right', [xinput.dPadUp] = 'D-Pad up', [xinput.leftShoulder] = 'Left shoulder', [xinput.leftThumb] = 'Left thumb', [xinput.rightShoulder] = 'Right shoulder', [xinput.rightThumb] = 'Right thumb', [xinput.start] = 'Start', [xinput.x] = 'X', [xinput.y] = 'Y'}
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local device_type, device_sub_type, device_features, buttons, left_trigger, right_trigger, thumb_lx, thumb_ly, thumb_rx, thumb_ry, left_motor, right_motor = xinput.getCapabilities(i)
        print('Controller ' .. i .. ':')
        print('\tDevice type: "' .. deviceTypes[device_type] .. '"')
        print('\tDevice sub-type: "' .. deviceSubTypes[device_sub_type] .. '"')
        print('\tDevice features:')
        print('\t\tForce feedback supported: ' .. if (device_features & xinput.deviceFeatureFFBSupported) == xinput.deviceFeatureFFBSupported then 'Yes' else 'No' end)
        print('\t\tWireless: ' .. if (device_features & xinput.deviceFeatureWireless) == xinput.deviceFeatureWireless then 'Yes' else 'No' end)
        print('\t\tVoice supported: ' .. if (device_features & xinput.deviceFeatureVoiceSupported) == xinput.deviceFeatureVoiceSupported then 'Yes' else 'No' end)
        print('\t\tPlug-in modules supported: ' .. if (device_features & xinput.deviceFeaturePMDSupported) == xinput.deviceFeaturePMDSupported then 'Yes' else 'No' end)
        print('\t\tNo navigation buttons: ' .. if (device_features & xinput.deviceFeatureNoNavigation) == xinput.deviceFeatureNoNavigation then 'Yes' else 'No' end)
        print('\tButtons:')
        for button_value, button_name in pairs(buttonNames) do
            print('\t\t' .. button_name .. ': ' .. if (buttons & button_value) == button_value then 'Yes' else 'No' end)
        end
        print('\tLeft trigger: ' .. left_trigger)
        print('\tRight trigger: ' .. right_trigger)
        print('\tLeft thumb X: ' .. thumb_lx)
        print('\tLeft thumb Y: ' .. thumb_ly)
        print('\tRight thumb X: ' .. thumb_rx)
        print('\tRight thumb Y: ' .. thumb_ry)
        print('\tLeft motor: ' .. left_motor)
        print('\tRight motor: ' .. right_motor)
    end
end
```