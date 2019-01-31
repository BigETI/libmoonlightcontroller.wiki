# *xinput.thumbRY*
This field represents the right thumb Y axis on a XInput device.

## Syntax
```Lua
xinput.thumbRY
```

# Value
3 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        print('Controller ' .. i .. ' right thumb Y axis: ' .. xinput.getAxis(i, xinput.thumbRY))
    end
end
```