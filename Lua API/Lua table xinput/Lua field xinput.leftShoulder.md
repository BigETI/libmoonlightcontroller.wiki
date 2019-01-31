# *xinput.leftShoulder*
This field represents the left shoulder button on a XInput device.

## Syntax
```Lua
xinput.leftShoulder
```

# Value
256 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.leftShoulder) == xinput.leftShoulder then
            print('Controller ' .. i .. ' presses left shoulder')
        end
    end
end
```