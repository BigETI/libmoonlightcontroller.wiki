# *xinput.y*
This field represents the Y button on a XInput device.

## Syntax
```Lua
xinput.y
```

# Value
32768 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.y) == xinput.y then
            print('Controller ' .. i .. ' presses Y')
        end
    end
end
```