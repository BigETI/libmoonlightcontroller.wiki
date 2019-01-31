# *MoonlightController::EXInputBatteryDeviceType_Gamepad*
This enumerator item represents the XInput gamepad battery device type.

## Syntax
```CPP
MoonlightController::EXInputBatteryDeviceType_Gamepad
```

## Returns
[MoonlightController::EXInputBatteryDeviceType](C++%20enumerator%20MoonlightController.EXInputBatteryDeviceType) => XInput gamepad battery device type

## Example
```CPP
using namespace std;
using namespace MoonlightController;

map<EXInputBatteryType, string> batteryTypes =
{
    {EXInputBatteryType_Disconnected, "Disconnected"},
    {EXInputBatteryType_Wired, "Wired"},
    {EXInputBatteryType_Alkaline, "Alkaline"},
    {EXInputBatteryType_NiMH, "Nickel metal hybrid"},
    {EXInputBatteryType_Unknown, "Unknown"}
};

vector<string> batteryLevel =
{
    "Empty",
    "Low",
    "Medium",
    "Full"
};

XInputBatteryInformation gamepad_battery_information, headset_battery_information;
XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        xinput_controller.GetBatteryInformation(i, EXInputBatteryDeviceType_Gamepad, gamepad_battery_information);
        xinput_controller.GetBatteryInformation(i, EXInputBatteryDeviceType_Headset, headset_battery_information);
        cout << "Controller " << (i + 1) << ":" << endl <<
            "\tGamepad battery type: \"" << batteryTypes[gamepad_battery_information.batteryType] << "\"" << endl <<
            "\tGamepad battery level: \"" << batteryLevel[gamepad_battery_information.batteryLevel] << "\"" << endl <<
            "\tHeadset battery type: \"" << batteryTypes[headset_battery_information.batteryType] << "\"" << endl <<
            "\tHeadset battery level: \"" << batteryLevel[headset_battery_information.batteryLevel] << "\"" << endl;
    }
}
```