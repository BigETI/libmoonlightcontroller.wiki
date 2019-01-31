# *MoonlightController::EXInputAxis_ThumbLY*
This enumerator item represents the left thumb Y axis of a XInput device.

## Syntax
```
MoonlightController::EXInputAxis_ThumbLY
```

## Returns
[MoonlightController::EXInputAxis](C++%20enumerator%20MoonlightController.EXInputAxis) => XInput left thumb Y axis

## Example
```CPP
using namespace std;
using namespace MoonlightController;

XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        cout << "Controller " << (i + 1) << " left thumb Y axis: " << xinput_controller.GetAxis(i, EXInputAxis_ThumbLY) << endl;
    }
}
```