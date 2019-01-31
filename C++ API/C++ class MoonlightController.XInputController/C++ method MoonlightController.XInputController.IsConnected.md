# *bool MoonlightController::XInputController::IsConnected(int controllerID)*
This method checks if a XInput device is connected.

## Syntax
```CPP
bool MoonlightController::XInputController::IsConnected(int controllerID)
```

## Parameters
- controllerID : int => XInput controller ID

## Returns
bool : "true" if XInput device is connected, otherwise "false"

## Example
```CPP
MoonlightController::XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        std::cout << "Controller " << (i + 1) << " is connected" << std::endl;
    }
}
```