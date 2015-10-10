nxt-python is a python driver/interface for the Lego Mindstorms NXT robot. The 1.x releases aim to improve on NXT_Python's interface and should be compatible with scripts which use it while the 2.x releases improve on the API in backwards-incompatible ways and will not work with NXT_Python scripts.
# Getting started

To start controlling your lego nxt robot with python, just follow the setup instructions on the Installation page.

# About nxt-python

nxt-python works by sending the direct commands detailed in LEGO's "Bluetooth Development Kit" to the nxt brick, and on occasion providing a greater level of abstraction. You can't compile and download code to run on the brick as in NXC. In the sensor module, support has been added for many third-party sensors using protocol information from the sensors' manufacturers or by reverse engineering demo programs for other languages.

NXT_Python (which nxt-python is based on) was written by Douglas P Lau back in May 2007. As it is nearly certain that no more updates will be made there, I have copied it here (under the GPL) with a slightly different name where it may enjoy active development and better documentation.

Note: The original NXT_Python 0.7 zipfile and tarfile are available on the releases page.

The code here is released under the Gnu GPL v3 or later and the documentation under the Creative Commons v3 or later. Example code snippets can probably be stolen unscrupulously.

Doing something cool with the library? We'd love to hear about it! Send an email to me or the mailing list and tell the story.

As always, there is room for more features which don't involve changing existing API methods. You can use the bug checker to make suggestions. 