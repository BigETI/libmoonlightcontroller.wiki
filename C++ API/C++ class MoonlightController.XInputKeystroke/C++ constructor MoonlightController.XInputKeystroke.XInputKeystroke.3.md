# *MoonlightController::XInputKeystroke::XInputKeystroke(MoonlightController::EXInputVirtualKey virtualKey, wchar_t unicode, MoonlightController::EXInputKeyboardStates keyboardStates, int userIndex, unsigned char hidCode)*
This constructor constructs a XInput keystroke object.

## Syntax
```CPP
MoonlightController::XInputKeystroke::XInputKeystroke(MoonlightController::EXInputVirtualKey virtualKey, wchar_t unicode, MoonlightController::EXInputKeyboardStates keyboardStates, int userIndex, unsigned char hidCode)
```

## Parameters
- virtualKey : [MoonlightController::EXInputVirtualKey](C++%20enumerator%20MoonlightController.EXInputVirtualKey) => XInput Virtual key
- unicode : wchar_t => Unicode character
- keyboardStates : [MoonlightController::EXInputKeyboardStates](C++%20enumerator%20MoonlightController.EXInputKeyboardStates) => XInput keyboard states
- userIndex : int => XInput user index
- hidCode : int => XInput HID code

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