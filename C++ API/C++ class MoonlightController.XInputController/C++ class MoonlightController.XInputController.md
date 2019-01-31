# *MoonlightController::XInputController*
This class contains attributes and methods for interacting with XInput devices.

## Constructors
- [MoonlightController::XInputController::XInputController()](C++%20constructor%20MoonlightController.XInputController.XInputController)

## Destructor
- [MoonlightController::XInputController::~XInputController()](C++%20destructor%20MoonlightController.XInputController.~XInputController)

## Methods
- [void MoonlightController::XInputController::GetAudioDeviceIDs(int controllerID, std::wstring & renderDeviceID, std::wstring & captureDeviceID)](C++%20method%20MoonlightController.XInputController.GetAudioDeviceIDs)
- [float MoonlightController::XInputController::GetAxis(int controllerID, MoonlightController::EXInputAxis axis)](C++%20method%20MoonlightController.XInputController.GetAxis)
- [MoonlightController::XInputBatteryInformation & MoonlightController::XInputController::GetBatteryInformation(int controllerID, MoonlightController::EXInputBatteryDeviceType batteryDeviceType, MoonlightController::XInputBatteryInformation & batteryInformation)](C++%20method%20MoonlightController.XInputController.GetBatteryInformation)
- [MoonlightController::EXInputButtons MoonlightController::XInputController::GetButtons(int controllerID)](C++%20method%20MoonlightController.XInputController.GetButtons)
- [MoonlightController::XInputCapabilities & MoonlightController::XInputController::GetCapabilities(int controllerID, MoonlightController::XInputCapabilities & capabilties)](C++%20method%20MoonlightController.XInputController.GetCapabilities)
- [MoonlightController::XInputKeystroke & MoonlightController::XInputController::GetKeystroke(int controllerID, MoonlightController::XInputKeystroke & keystroke)](C++%20method%20MoonlightController.XInputController.GetKeystroke)
- [bool MoonlightController::XInputController::IsConnected(int controllerID)](C++%20method%20MoonlightController.XInputController.IsConnected)
- [void MoonlightController::XInputController::SetVibration(int controllerID, float leftMotor, float rightMotor)](C++%20method%20MoonlightController.XInputController.SetVibration)