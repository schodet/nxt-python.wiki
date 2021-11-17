# Installation Instructions

## Linux

You will need version 3.6 (or later 3.x) of Python, most modern systems
already have this installed.

Download the latest source package and extract it. Open a terminal and run `cd
nxt-python` (or whatever directory you put it in). Then run `python3 setup.py
install`. If the word ‘error’ is not anywhere in the text that is printed,
then great. If it is, then follow the error instructions to resolve the issue
(or create an [issue](https://github.com/schodet/nxt-python/issues) about it,
and we'll try to help you out).

For USB communications, download and install
[PyUSB](https://github.com/pyusb/pyusb) using pip. You might need to add a
udev rule to give your account permission to control the NXT (TODO, add
instructions to install an udev rule).

For Bluetooth communications, install
[PyBluez](https://github.com/pybluez/pybluez), or on Debian-based systems, you
can simply run `sudo apt-get install python-bluez`. You will also need a
compatible Bluetooth dongle, if your computer doesn’t already support
Bluetooth.

## Windows

You will need Python 3.6 or later.

Please contribute install instructions for Windows.

### For USB Communication

Download and install [PyUSB](https://github.com/pyusb/pyusb). USB has a
history of being dodgy on Windows, so if the brick can't be found when it
should, try bluetooth.

### For Bluetooth Communication

Download and install [PyBluez](https://github.com/pybluez/pybluez). You will
also need a compatible Bluetooth dongle, if your computer doesn’t already
support Bluetooth.

## Mac

To use NXT-Python on Mac, you will need Python 3.6 or higher.

Download the latest source package from the downloads page and extract it.
Open a terminal, move to the nxt-python directory using `cd nxt-python` (or
whatever directory you put it in), and run `python3 setup.py install`. To test
the installation, run one of the programs in the scripts directory.

# Checking out the git to get the latest development version

You will need to download the git client for your OS. Follow the instructions
in the [Github help articles](https://help.github.com/articles/set-up-git/) if
you haven't done this before. Once you have a source tree, follow the
installation instructions in the README (which basically amount to running
`python setup.py install`).

# Then What?

Now that you have successfully installed NXT-python and one or more of the
communication packages (PyUSB, PyBluez, or LightBlue), you can start using
your nxt brick.

See [the tutorial page](https://github.com/schodet/nxt-python/wiki/Tutorial)
or the examples in the examples folder for usage instructions.
