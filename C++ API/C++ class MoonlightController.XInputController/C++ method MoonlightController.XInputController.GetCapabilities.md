# *MoonlightController::XInputCapabilities & MoonlightController::XInputController::GetCapabilities(int controllerID, MoonlightController::XInputCapabilities & capabilties)*
This method

## Syntax
```CPP
MoonlightController::XInputCapabilities & MoonlightController::XInputController::GetCapabilities(int controllerID, MoonlightController::XInputCapabilities & capabilties)
```

## Parameters
- controllerID : int => XInput controller ID
- capabilties : [MoonlightController::XInputCapabilities](C++%20class%20MoonlightController.XInputCapabilities) & => XInput device capabilities output

## Returns
[MoonlightController::XInputCapabilities](C++%20class%20MoonlightController.XInputCapabilities) & => XInput device capabilities

## Example
```CPP
using namespace std;
using namespace MoonlightController;

map<EXInputDeviceType_Gamepad, string> deviceTypes =
{
    { EXInputDeviceType_Gamepad, "Gamepad" }
};

map<EXInputDeviceSubType, string> deviceSubTypes =
{
    { EXInputDeviceSubType_Unknown, "Unknown" },
    { EXInputDeviceSubType_Gamepad, "Gamepad" },
    { EXInputDeviceSubType_Wheel, "Wheel" },
    { EXInputDeviceSubType_ArcadeStick, "Arcade stick" },
    { EXInputDeviceSubType_FlightStick, "Flight stick" },
    { EXInputDeviceSubType_DancePad, "Dance pad" },
    { EXInputDeviceSubType_Guitar, "Guitar" },
    { EXInputDeviceSubType_GuitarAlternate, "Guitar alternate" },
    { EXInputDeviceSubType_GuitarBass, "Guitar bass" },
    { EXInputDeviceSubType_DrumKit, "Drum kit" },
    { EXInputDeviceSubType_ArcadePad, "Arcade pad" }
};

map<EXInputButton, string> buttonNames =
{
    { EXInputButton_A, "A" },
    { EXInputButton_B, "B" },
    { EXInputButton_Back, "Back" },
    { EXInputButton_DPadDown, "D-Pad down" },
    { EXInputButton_DPadLeft, "D-Pad left" },
    { EXInputButton_DPadRight, "D-Pad right" },
    { EXInputButton_DPadUp, "D-Pad up" },
    { EXInputButton_LeftShoulder, "Left shoulder" },
    { EXInputButton_LeftThumb, "Left thumb" },
    { EXInputButton_RightShoulder, "Right shoulder" },
    { EXInputButton_RightThumb, "Right thumb" },
    { EXInputButton_Start, "Start" },
    { EXInputButton_X, "X" },
    { EXInputButton_Y, "Y" }
};

XInputCapabilities capabilities;
XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        xinput_controller.GetCapabilities(i, capabilities);
        cout << "Controller ' << (i + 1) << ":" << endl <<
            "\tDevice type: \"" << deviceTypes[capabilities.deviceType] << "\"" << endl <<
            "\tDevice sub-type: \"" << deviceSubTypes[capabilities.deviceSubType] << "\"" <<
            "\tDevice features:" << endl <<
            "\t\tForce feedback supported: " << (((capabilities.deviceFeatures & EXInputDeviceFeatures_FFBSupported) == EXInputDeviceFeatures_FFBSupported) ? "Yes" : "No")) << endl <<
            "\t\tWireless: " << (((capabilities.deviceFeatures & EXInputDeviceFeatures_Wireless) == EXInputDeviceFeatures_Wireless) ? "Yes" : "No")) << endl <<
            "\t\tVoice supported: " << (((capabilities.deviceFeatures & EXInputDeviceFeatures_VoiceSupported) == EXInputDeviceFeatures_VoiceSupported) ? "Yes" : "No")) << endl <<
            "\t\tPlug-in modules supported: " << (((capabilities.deviceFeatures & EXInputDeviceFeatures_PMDSupported) == EXInputDeviceFeatures_PMDSupported) ? "Yes" : "No")) << endl <<
            "\t\tNo navigation buttons: " << (((capabilities.deviceFeatures & EXInputDeviceFeatures_NoNavigation) == EXInputDeviceFeatures_NoNavigation) ? "Yes" : "No")) << endl <<
            "\tButtons:" << endl;
        for pair<EXInputButton, string> button_name : buttonNames)
        {
            cout << "\t\t" << button_name.second .. ': ' .. (((buttons & button_name.first) == button_name.first) ? "Yes" : "No")) << endl;
        }
        end
        cout << "\tLeft trigger: " << capabilities.leftTrigger << endl <<
            "\tRight trigger: " << capabilities.rightTrigger << endl <<
            "\tLeft thumb X: " << capabilities.thumbLX << endl <<
            "\tLeft thumb Y: " << capabilities.thumbLY << endl <<
            "\tRight thumb X: " << capabilities.thumbRX << endl <<
            "\tRight thumb Y: " << capabilities.thumbRY << endl <<
            "\tLeft motor: " << capabilities.leftMotor << endl <<
            "\tRight motor: " << capabilities.rightMotor << endl;
    }
}
```