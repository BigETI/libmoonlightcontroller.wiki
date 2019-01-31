# *MoonlightController::EXInputAxis_ThumbRY*
This enumerator item represents the right thumb Y axis of a XInput device.

## Syntax
```
MoonlightController::EXInputAxis_ThumbRY
```

## Returns
[MoonlightController::EXInputAxis](C++%20enumerator%20MoonlightController.EXInputAxis) => XInput right thumb Y axis

## Example
```CPP
using namespace std;
using namespace MoonlightController;

XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        cout << "Controller " << (i + 1) << " right thumb Y axis: " << xinput_controller.GetAxis(i, EXInputAxis_ThumbRY) << endl;
    }
}
```