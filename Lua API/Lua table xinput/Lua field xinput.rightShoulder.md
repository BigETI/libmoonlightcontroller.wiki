# *xinput.rightShoulder*
This field represents the right shoulder button on a XInput device.

## Syntax
```Lua
xinput.rightShoulder
```

# Value
512 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.rightShoulder) == xinput.rightShoulder then
            print('Controller ' .. i .. ' presses right shoulder')
        end
    end
end
```