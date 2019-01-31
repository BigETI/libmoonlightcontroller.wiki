# *xinput.leftThumb*
This field represents the left thumb button on a XInput device.

## Syntax
```Lua
xinput.leftThumb
```

# Value
64 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.leftThumb) == xinput.leftThumb then
            print('Controller ' .. i .. ' presses left thumb')
        end
    end
end
```