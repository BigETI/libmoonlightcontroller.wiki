# *MoonlightController::XInputKeystroke & MoonlightController::XInputController::GetKeystroke(int controllerID, MoonlightController::XInputKeystroke & keystroke)*
This method gets the keystroke of a XInput device.

## Syntax
```CPP
MoonlightController::XInputKeystroke & MoonlightController::XInputController::GetKeystroke(int controllerID, MoonlightController::XInputKeystroke & keystroke)
```

## Parameters
- controllerID : int => XInput controller ID
- keystroke : [MoonlightController::XInputKeystroke](C++%20class%20MoonlightController.XInputKeystroke) & => XInput keystroke output

## Returns
[MoonlightController::XInputKeystroke](C++%20class%20MoonlightController.XInputKeystroke) & => XInput keystroke

## Example
```CPP
using namespace std;
using namespace MoonlightController;

XInputKeystroke keystroke;
XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        xinput_controller.GetKeystroke(i, keystroke);
        cout << "Controller " << (i + 1) << ":" << endl <<
            "\tVirtual key: " << keystroke.virtualKey << endl <<
            "\tUnicode: " << keystroke.unicode << endl <<
            "\tKeyboard states: " << keystroke.keyboardStates << endl <<
            "\tUser index: " << keystroke.userIndex << endl <<
            "\tHID code: " << keystroke.hidCode << endl;
    }
}
```