# *xinput.getAudioDeviceIDs(controllerID)*
This function gets all audio device IDs attached to the XInput device.

## Syntax
```Lua
renderDeviceID, captureDeviceID = xinput.getAudioDeviceIDs(controllerID)
```

## Parameters
- controllerID : integer => Controller ID, starting from 1

## Return values
- renderDeviceID : string => Render device ID
- captureDeviceID : string => Capture device ID

## Example
```Lua
for i=1, xinput.maxControllers do
    if xinput.isConnected(i) then
        local render_device_id, capture_device_id = xinput.getAudioDeviceIDs(i)
        print('Controller ' .. i .. ':')
        print('\tRender device ID: "' .. render_device_id .. '"')
        print('\tCapture device ID: "' .. capture_device_id .. '"')
    end
end
```