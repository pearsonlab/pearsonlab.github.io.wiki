# Setting up a display computer

Notes on what I did to get the new display computer up and running:

1. **Disable** fast startup on Windows ([link](http://lifehacker.com/enable-this-setting-to-make-windows-10-boot-up-faster-1743697169))
1. [Installed Ubuntu from a flash drive](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-windows)
1. Under Settings > Appearance, make sure screen never switches off, sleeps, or goes to lock mode automatically.
1. Set up Git
  - required `apt-get install git`
  - I generated an ssh key for [Pearsonlab-Bot](https://github.com/pearsonlab-bot)
1. Use git to clone task repositories
  - **Note**: be sure to clean up any hidden files in the `movies` subdirectory of the tasks. Files like `._some_movie_name.mp4` are not real movie files, but some tasks try to read these and will crash.

## Installing PsychoPy:
This was an unexpected pain.

1. I followed the [directions](http://www.psychopy.org/installation.html#linux) for Ubuntu
1. But the NeuroDebian package did not instal MoviePy so...
  1. `pip install moviepy`
1. But the stim movies didn't play so...
  1. open said movies from default movie player, which prompted me to install gstreamer plugin
1. At some point in this sequence, I had to go into settings and change the audio library from `['pyo', 'pygame']` to `['pygame', 'pyo']`. Something about a server not booted error.

## Getting the joystick to work with PsychoPy
**This issue should be fixed in the next release of PsychoPy (1.84.0)**

1. I kept getting a funky error about not being able to import `pyglet.base.input`. I think this is because the `pyglet` installed by NeuroDebian is too new, and that submodule no longer exists.
1. So I had to go in and comment out [this line](https://github.com/psychopy/psychopy/blob/1.83.04/psychopy/hardware/joystick/__init__.py#L36)
  - comments say that the window and joystick backend should match, but I had no problem using a pyglet window
