# *MoonlightController::EXInputAxis_LeftTrigger*
This enumerator item represents the left trigger axis of a XInput device.

## Syntax
```
MoonlightController::EXInputAxis_LeftTrigger
```

## Returns
[MoonlightController::EXInputAxis](C++%20enumerator%20MoonlightController.EXInputAxis) => XInput left trigger axis

## Example
```CPP
using namespace std;
using namespace MoonlightController;

XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        cout << "Controller " << (i + 1) << " left trigger axis: " << xinput_controller.GetAxis(i, EXInputAxis_LeftTrigger) << endl;
    }
}
```