# *MoonlightController::XInputKeystroke & MoonlightController::XInputKeystroke::operator = (const MoonlightController::XInputKeystroke & keystroke)*
This operator assigns XInput keystroke into a XInput keystroke object.

## Syntax
```CPP
MoonlightController::XInputKeystroke & MoonlightController::XInputKeystroke::operator = (const MoonlightController::XInputKeystroke & keystroke)
```

## Parameters
- keystroke : const [MoonlightController::XInputKeystroke](C++%20class%20MoonlightController.XInputKeystroke) & => XInput keystroke

## Returns
[MoonlightController::XInputKeystroke](C++%20class%20MoonlightController.XInputKeystroke) & => This object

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