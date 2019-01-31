# *int MoonlightController::XInputKeystroke::userIndex*
This attribute represents the user index of a XInput keystroke.

## Syntax
```CPP
int MoonlightController::XInputKeystroke::userIndex
```

## Returns
int => User index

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