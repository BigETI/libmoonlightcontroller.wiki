# *xinput.maxControllers*
This field represents the maximum amount of XInput devices which can be connected.

## Syntax
```Lua
xinput.maxControllers
```

# Value
4 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        print('Controller ' .. i .. ' is connected')
    end
end
```