# Setup

First, import the track_face() function from the nosedrive library.

``` python
from nosedrive import track_face
```

Then, we need to be able to read the settings json that must be passed as argument when executing the script.

``` python
import sys
import json
options_file_name = sys.argv[1]
```

We also need to setup libraries for the virtual device that we are going to use, to simulate inputs for videogames. In this example, we'll use the vgamepad library to simulate gamepad inputs. This strongly depends on the videogame we want to play with our script.

``` python
# Init Gamepad controller
import vgamepad as vg # https://pypi.org/project/vgamepad/   https://github.com/ViGEm/ViGEmBus
gamepad = vg.VX360Gamepad()
```

# Custom logic
Now we write a function to define the logic that will bind our face movements to the inputs we want to simulate.

The parameters of our function we'll be passed by the track_face() function we are going to call later on.
The way we use those parameters inside our function also depends on how we decide to simulate the inputs and on the library we choose to use for that purpose.

In this example, we are gonna bind the Nose Horizontal movement to the Left Joystick Horizontal Axis of the virtual gamepad and the Nose Vertical movement to the Left Joystick Vertical Axis, using the vgamepad library.

``` python
def logic(nose_x, nose_y, mouth_x, head_tilt, trigger_eyebrows, trigger_mouth_open):
  gamepad.left_joystick_float(x_value_float=nose_x, y_value_float=nose_y)

  gamepad.update()
  gamepad.reset()
```

# Ending
This is to read the settings JSON file and return a JSON object as dictionary.

``` python
options_file = open(options_file_name) # Opening JSON file
options = json.load(options_file) # returns JSON object as a dictionary
options_file.close() # Closing file
```

Finally we call the track_face() function, passing both the logic function we defined above and the settings dictionary as parameters:

``` python
track_face(logic, options)
```
