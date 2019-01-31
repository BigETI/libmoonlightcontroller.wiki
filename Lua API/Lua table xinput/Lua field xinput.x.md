# *xinput.x*
This field represents the X button on a XInput device.

## Syntax
```Lua
xinput.x
```

# Value
16384 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.x) == xinput.x then
            print('Controller ' .. i .. ' presses X')
        end
    end
end
```