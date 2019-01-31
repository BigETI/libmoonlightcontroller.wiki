# *xinput.leftTrigger*
This field represents the left trigger axis on a XInput device.

## Syntax
```Lua
xinput.leftTrigger
```

# Value
4 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        print('Controller ' .. i .. ' left trigger axis: ' .. xinput.getAxis(i, xinput.leftTrigger))
    end
end
```