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