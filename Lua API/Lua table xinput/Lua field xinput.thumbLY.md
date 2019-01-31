# *xinput.thumbLY*
This field represents the left thumb Y axis on a XInput device.

## Syntax
```Lua
xinput.thumbLY
```

# Value
1 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        print('Controller ' .. i .. ' left thumb Y axis: ' .. xinput.getAxis(i, xinput.thumbLY))
    end
end
```