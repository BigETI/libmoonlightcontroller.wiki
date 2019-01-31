# *xinput.rightThumb*
This field represents the right thumb button on a XInput device.

## Syntax
```Lua
xinput.rightThumb
```

# Value
128 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.rightThumb) == xinput.rightThumb then
            print('Controller ' .. i .. ' presses right thumb')
        end
    end
end
```