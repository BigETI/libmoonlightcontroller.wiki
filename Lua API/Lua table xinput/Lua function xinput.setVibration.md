# *xinput.setVibration(controllerID, leftMotor, rightMotor)*
This functions sets the vibration of a XInput device.

## Syntax
```Lua
xinput.setVibration(controllerID, leftMotor, rightMotor)
```

## Parameters
- controllerID : integer => Controller ID, starting from 1
- leftMotor : number => Left motor amplitude from 0.0 to 1.0
- rightMotor : number => Right motor amplitude from 0.0 to 1.0

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        xinput.setVibration(i, 1.0, 1.0)
    end
end
```