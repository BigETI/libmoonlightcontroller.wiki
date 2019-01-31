# *MoonlightController::EXInputAxis_ThumbLX*
This enumerator item represents the left thumb X axis of a XInput device.

## Syntax
```
MoonlightController::EXInputAxis_ThumbLX
```

## Returns
[MoonlightController::EXInputAxis](C++%20enumerator%20MoonlightController.EXInputAxis) => XInput left thumb X axis

## Example
```CPP
using namespace std;
using namespace MoonlightController;

XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        cout << "Controller " << (i + 1) << " left thumb X axis: " << xinput_controller.GetAxis(i, EXInputAxis_ThumbLX) << endl;
    }
}
```