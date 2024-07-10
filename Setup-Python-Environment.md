Welcome to the Nose-Drive wiki!

Here you can find tips on how to create scripts using the [nosedrive](https://pypi.org/project/nosedrive/) Python library, which allows to easily customize how the tracking of your face will affect the simulation of gamepad, keyboard or mouse events, on a virtual device.

# Python environment
Setting up a virtual environment is strongly recommended to avoid conflict between libraries or the pollution of your system Python.
This can be done in many ways, for example with venv or Anaconda.

## Working with Anaconda
* Install [Miniconda](https://docs.anaconda.com/free/miniconda/index.html)
* (Optional) You can add Anaconda prompt to right click menu following [these steps](https://gist.github.com/jiewpeng/8ba446acf329b1801bf91db767d179ea)
* Open Anaconda prompt and navigate to Nose Drive root folder

Now we will create a conda environment called "nosedrive", or whatever you like. Python 3.10 is the suggested Python version for now, but even higher versions should work fine:

 `conda create -n nosedrive python=3.10`

Let's then proceed in activating our new environment:

`conda activate py310`

And then we will install the nosedrive library:

`pip install nosedrive`

Then you can execute every script with python, for example the command

`python Drive.py drive_settings.json`

will execute the Drive.py script with the settings defined in the file drive_settings.json