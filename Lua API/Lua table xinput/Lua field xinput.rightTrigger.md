# *xinput.rightTrigger*
This field represents the right trigger axis on a XInput device.

## Syntax
```Lua
xinput.rightTrigger
```

# Value
5 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        print('Controller ' .. i .. ' right trigger axis: ' .. xinput.getAxis(i, xinput.rightTrigger))
    end
end
```