# *xinput.thumbRX*
This field represents the right thumb X axis on a XInput device.

## Syntax
```Lua
xinput.thumbRX
```

# Value
2 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        print('Controller ' .. i .. ' right thumb X axis: ' .. xinput.getAxis(i, xinput.thumbRX))
    end
end
```