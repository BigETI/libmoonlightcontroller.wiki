# *xinput.b*
This field represents the B button on a XInput device.

## Syntax
```Lua
xinput.b
```

# Value
8192 : integer

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        if (xinput.getButtons(i) & xinput.b) == xinput.b then
            print('Controller ' .. i .. ' presses B')
        end
    end
end
```