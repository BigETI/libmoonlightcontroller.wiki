# *float MoonlightController::XInputController::GetAxis(int controllerID, MoonlightController::EXInputAxis axis)*
This method gets the axis value from an axis.

## Syntax
```CPP
float MoonlightController::XInputController::GetAxis(int controllerID, MoonlightController::EXInputAxis axis)
```

## Parameters
- controllerID : int => XInput controller ID
- axis : [MoonlightController::EXInputAxis](C++%20enumerator%20MoonlightController.EXInputAxis) => XInput axis

## Returns
float => Axis value

## Example
```CPP
using namespace std;
using namespace MoonlightController;

vector<string> axisNames =
{
    "Left thumb X",
    "Left thumb Y",
    "Right thumb X",
    "Right thumb Y",
    "Left trigger",
    "Right trigger"
};

XInputController xinput_controller;
for (int i(0), j; i < XInputController::MaxControllers; i++)
{
    cout << "Controller " << (i + 1) << ":" << endl;
    for (j = 0; j < axisNames.size(); j++)
    {
        cout << "\t\t" << axisNames[j] << ": " << xinput_controller.GetAxis(i, j)) << endl;
    }
}
```