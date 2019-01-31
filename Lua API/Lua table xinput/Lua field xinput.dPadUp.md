# *xinput.dPadUp*
This field represents the d-pad up button on a XInput device.

## Syntax
```Lua
xinput.dPadUp
```

# Value
1 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.dPadUp) == xinput.dPadUp then
            print('Controller ' .. i .. ' presses d-pad up')
        end
    end
end
```