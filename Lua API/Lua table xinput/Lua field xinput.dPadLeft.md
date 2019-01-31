# *xinput.dPadLeft*
This field represents the d-pad left button on a XInput device.

## Syntax
```Lua
xinput.dPadLeft
```

# Value
4 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.dPadLeft) == xinput.dPadLeft then
            print('Controller ' .. i .. ' presses d-pad left')
        end
    end
end
```