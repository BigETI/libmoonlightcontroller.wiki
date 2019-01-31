# *xinput.a*
This field represents the A button on a XInput device.

## Syntax
```Lua
xinput.a
```

# Value
4096 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.a) == xinput.a then
            print('Controller ' .. i .. ' presses A')
        end
    end
end
```