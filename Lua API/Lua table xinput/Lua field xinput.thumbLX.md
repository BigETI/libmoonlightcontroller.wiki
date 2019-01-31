# *xinput.thumbLX*
This field represents the left thumb X axis on a XInput device.

## Syntax
```Lua
xinput.thumbLX
```

# Value
0 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        print('Controller ' .. i .. ' left thumb X axis: ' .. xinput.getAxis(i, xinput.thumbLX))
    end
end
```