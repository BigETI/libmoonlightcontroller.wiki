# *xinput.getKeystroke(controllerID)*
This functions gets the keystroke of a XInput device.

## Syntax
```Lua
virtualKey, unicode, keyboardStates, userIndex, hidCode = xinput.getKeystroke(controllerID)
```

## Parameters
- controllerID : integer => Controller ID, starting from 1

## Return values
- virtualKey : integer => Virtual key
- unicode : integer => Unicode character
- keyboardStates : integer => Keyboard states as bitset
- userIndex : integer => User index
- hidCode : integer => HID code

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local virtual_key, unicode, keyboard_states, user_index, hid_code = xinput.getKeystroke(i)
        print('Controller ' .. i .. ':')
        print('\tVirtual key: ' .. virtual_key)
        print('\tUnicode: ' .. unicode)
        print('\tKeyboard states: ' .. keyboard_states)
        print('\tUser index: ' .. user_index)
        print('\tHID code: ' .. hid_code)
    end
end
```