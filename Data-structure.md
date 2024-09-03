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
* The calibration time represent the amount of time that