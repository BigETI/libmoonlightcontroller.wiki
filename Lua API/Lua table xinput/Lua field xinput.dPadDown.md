# *xinput.dPadDown*
This field represents the d-pad down button on a XInput device.

## Syntax
```Lua
xinput.dPadDown
```

# Value
2 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.dPadDown) == xinput.dPadDown then
            print('Controller ' .. i .. ' presses d-pad down')
        end
    end
end
```