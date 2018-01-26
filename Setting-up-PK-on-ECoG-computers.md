Consider this a general template for running our PsychoPy tasks on the Windows ECoG computers.

**NB:** We have to do it this way (rather than using standalone PsychoPy) because our task uses a joystick, the joystick prints to the screen, that overruns a buffer, and that (ultimately) causes the task to crash.

# Installing Python

## Use (Mini)Conda
There's no point in trying to do scientific Python without the Anaconda stack at this point. The vanilla Python installer won't come with NumPy, SciPy, or any number of other things we need. So in order to get all the goodies without doing the full 3GB install, we'll use [MiniConda](https://conda.io/miniconda.html):

1. Download the Windows installer for Python 2.7. You can verify that the system is 64bit by checking System under Control Panel.

1. Run the installer. Agree to the license, install only for the current user, and put the files in the default directory (`Miniconda2`).

1. Don't check the box to add Anaconda to the PATH. Leave the second box checked to ensure that the system uses Anaconda as the default Python.