# *xinput.back*
This field represents the back button on a XInput device.

## Syntax
```Lua
xinput.back
```

# Value
32 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.back) == xinput.back then
            print('Controller ' .. i .. ' presses back')
        end
    end
end
```