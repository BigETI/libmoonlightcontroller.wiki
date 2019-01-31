# *MoonlightController::EXInputAxis_RightTrigger*
This enumerator item represents the right trigger axis of a XInput device.

## Syntax
```
MoonlightController::EXInputAxis_RightTrigger
```

## Returns
[MoonlightController::EXInputAxis](C++%20enumerator%20MoonlightController.EXInputAxis) => XInput right trigger axis

## Example
```CPP
using namespace std;
using namespace MoonlightController;

XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        cout << "Controller " << (i + 1) << " right trigger axis: " << xinput_controller.GetAxis(i, EXInputAxis_RightTrigger) << endl;
    }
}
```