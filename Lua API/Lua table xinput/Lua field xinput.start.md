# *xinput.start*
This field represents the start button on a XInput device.

## Syntax
```Lua
xinput.start
```

# Value
16 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.start) == xinput.start then
            print('Controller ' .. i .. ' presses start')
        end
    end
end
```