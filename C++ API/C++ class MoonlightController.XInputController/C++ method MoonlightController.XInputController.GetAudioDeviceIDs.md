# *void MoonlightController::XInputController::GetAudioDeviceIDs(int controllerID, std::wstring & renderDeviceID, std::wstring & captureDeviceID)*
This method checks if a XInput device is connected.

## Syntax
```CPP
void MoonlightController::XInputController::GetAudioDeviceIDs(int controllerID, std::wstring & renderDeviceID, std::wstring & captureDeviceID)
```

## Parameters
- controllerID : int => XInput controller ID
- renderDeviceID : std::wstring => XInput render device ID output
- captureDeviceID : std::wstring => XInput capture device ID output

## Example
```CPP
using namespace std;
using namespace MoonlightController;

XInputController xinput_controller;
wstring render_device_id, capture_device_id;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        xinput_controller.GetAudioDeviceIDs(i, render_device_id, capture_device_id);
        wcout << L"Controller " << (i + 1) << ":" << endl <<
            L"\tRender device ID: \"" << render_device_id << endl <<
            L"\tCapture device ID: \"" << capture_device_id << endl;
    }
}
```