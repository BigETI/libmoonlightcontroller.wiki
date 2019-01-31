# *xinput.dPadRight*
This field represents the d-pad right button on a XInput device.

## Syntax
```Lua
xinput.dPadRight
```

# Value
8 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.dPadRight) == xinput.dPadRight then
            print('Controller ' .. i .. ' presses d-pad right')
        end
    end
end
```