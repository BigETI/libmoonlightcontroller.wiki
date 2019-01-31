# *MoonlightController::XInputController::~XInputController()*
This destructor destructs a XInput controller object.

## Syntax
```CPP
MoonlightController::XInputController::~XInputController()
```

## Example
```CPP
using namespace std;
using namespace MoonlightController;

XInputController xinput_controller;
for (int i(0); i < XInputController::MaxControllers; i++)
{
    if (xinput_controller.IsConnected(i))
    {
        cout << "Controller " << (i + 1) << " is connected" << endl;
    }
}
```