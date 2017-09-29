Being the enterprising, creative individual that you are, you've decided to write an automatic Llama feeder. The code is as shown below:
``` python
import nxt
from nxt.motor import *
# This program has an error in it.

def feed_llama():
   m = Motor(b, PORT_A)
   m.turn(100, 90)
   m.turn(100, -90) # This is the error - the angle must be positive, and the motor power should be negative instead

b = nxt.locator.find_one_brick()
llamas = ["polka dot", "hairy", "noisy", "stripy"]
# You have a very strange taste in llama names...

for llama in llamas:
   feed_llama()
```
However, as soon as you run it, you get a big error!
``` python
Traceback (most recent call last):
  File "<stdin>", line 2, in <module>
  File "<stdin>", line 4, in feed_llama
  File "/usr/lib/python2.7/site-packages/nxt/motor.py", line 163, in turn
    raise ValueError, "tacho_units must be greater than 0!"
ValueError: tacho_units must be greater than 0!
```
Looks like your llama feeding dreams are down the drain. Humour aside, there are plenty of ways in which you can get help on your current issue.

## Is there an error in your code?
1. Check the issue tracker, using [this filter](https://github.com/Eelviny/nxt-python/issues?q=label%3Aquestion). This will highlight questions from other people, and maybe someone has had the same issue as you. You should **always** check to see if the question already exists before creating a new issue.
2. If you can't find anything there, you may wish to try searching through the [old mailing list](https://groups.google.com/forum/#!forum/nxt-python). While a lot of information may be outdated, it can still help.
3. If, after all that searching, you can't find anything, you can create a [new issue](https://github.com/Eelviny/nxt-python/issues/new) in the issue tracker. Please read the [issue rules](https://github.com/Eelviny/nxt-python/wiki/Issue-Rules) before posting.

## Is there an error in our code?
If you're absolutely sure the problem is not on your end, then it must be on ours. Bugs are present everywhere in the latest repository branches, and there may be bugs present in newly released versions.

1. Check that the bug has not already been reported, by searching the issue tracker with [this filter](https://github.com/Eelviny/nxt-python/issues?q=label%3Abug+is%3Aissue+is%3Aopen).
2. If you can't find it, feel free to create a [new issue](https://github.com/Eelviny/nxt-python/issues/new). Please read the [issue rules](https://github.com/Eelviny/nxt-python/wiki/Issue-Rules) before posting.

## Anything else
If you've got the next bright idea for an addition to the module, create an issue about it. Just keep in mind that it may take a while to be created, if it's taken on at all. The best way to get your ideas included is to code it yourself and submit a [pull request](https://github.com/Eelviny/nxt-python/pulls). This is open source; all contributions are welcome!

If you've got an issue that you want to keep private or is not directly connected to the project, please message [Eelviny](https://github.com/Eelviny), the repository maintainer. Please keep everything else in the issue tracker!