# *MoonlightController::XInputBatteryInformation::XInputBatteryInformation(MoonlightController::EXInputBatteryType batteryType, MoonlightController::EXInputBatteryLevel batteryLevel)*
This constructor constructs a XInput battery information object.

## Syntax
```CPP
MoonlightController::XInputBatteryInformation::XInputBatteryInformation(MoonlightController::EXInputBatteryType batteryType, MoonlightController::EXInputBatteryLevel batteryLevel)
```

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

XInputBatteryInformation battery_information;
XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        xinput_controller.GetBatteryInformation(i, EXInputBatteryDeviceType_Gamepad, battery_information);
        XInputBatteryInformation gamepad_battery_information(battery_information.batteryType, battery_information.batteryLevel);
        xinput_controller.GetBatteryInformation(i, EXInputBatteryDeviceType_Headset, headset_battery_information);
        XInputBatteryInformation headset_battery_information(battery_information.batteryType, battery_information.batteryLevel);
        cout << "Controller " << (i + 1) << ":" << endl <<
            "\tGamepad battery type: \"" << batteryTypes[gamepad_battery_information.batteryType] << "\"" << endl <<
            "\tGamepad battery level: \"" << batteryLevel[gamepad_battery_information.batteryLevel] << "\"" << endl <<
            "\tHeadset battery type: \"" << batteryTypes[headset_battery_information.batteryType] << "\"" << endl <<
            "\tHeadset battery level: \"" << batteryLevel[headset_battery_information.batteryLevel] << "\"" << endl;
    }
}
```