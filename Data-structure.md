# Settings data

This is an example of the JSON setting data files that can be read by the Nose-Drive scripts.

``` json
{
    "nose_horizontal_sensibility": 2,
    "nose_vertical_sensibility": 3,
    "mouth_horizontal_sensibility": 2,
    "eyebrows_sensibility": 3,
    "pause": "P",
    "reset_pos": "N",
    "calibration_time": 3,
    "camera": 1
}
```
* Sensibility values can range between 0 to 5.
* "pause" and "reset_pos" keys can have alphanumeric values (not case sensitive) and represent the keyboard keys that you would be able to use to pause gamepad emulation or reset the base position while your Nose-Drive script is running.
* The calibration time represents the amount of time that the program will wait before starting to emulate the gamepad/keyboard controls, after you run the script.
* "camera" is an int number representing the index of the camera device that you intend to use for the face tracking.


# Logic data

The logic data is only useful when using the Nose-Drive GUI software.

It is a JSON file that bounds a certain movemento to a certain gamepad input, as shown in the following example:

``` json
{
    "nose_right": "Right Joystick Right",
    "nose_left": "Right Joystick Left",
    "nose_up": "Left Joystick Up",
    "nose_down": "Left Joystick Down",
    "eyebrows": "A",
    "mouth_right": "Dpad Right",
    "mouth_left": "Dpad Left"
}
```

## Manually start the script for custom logic
You can manually start the script that can read and execute this kind of logic JSON files with the following command:
 `python custom.py my_settings.json my_logic.json`

where
* this is the script to use: [custom.py](https://github.com/Fondazione-ASPHI/Nose-Drive/blob/main/Nose_Drive_GUI/bin/Debug/net6.0-windows/custom.py)
* my_settings.json is your json settings file, as shown above
* my_logic.json is your json logic file, as shown above

## Gamepad inputs names
This is the list of the gamepad actions that can be recognized by the Nose-Drive GUI software:
* Left Joystick Right
* Left Joystick Left
* Left Joystick Up
* Left Joystick Down
* Right Joystick Right
* Right Joystick Left
* Right Joystick Up
* Right Joystick Down
* A
* B
* X
* Y
* LT
* RT
* LB
* RB
* Start
* Select
* Dpad Right
* Dpad Left
* Dpad Up
* Dpad Down
* Right Thumb
* Left Thumb
* Home