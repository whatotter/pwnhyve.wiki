it is very easy to make your own plugins due to my half assed plugins system

here is an example plugin:
```python
from PIL import ImageFont
from core.SH1106.screen import *


def hello(args:list):
    canvas, display, image, GPIO = args[0], args[1], args[2], args[3] # define stuff (theres probably a better way of doing this)

    print("hello world")

    fullClear(canvas) # clear the screen, leaving a blank canvas to draw on

    canvas.text((10, 10), "hello world", fill=0) # add text at x 10 y 10

    display.ShowImage(display.getbuffer(image)) # show image pillow made

    waitForKey(GPIO) # wait for button press
    while checkIfKey(GPIO): pass # button rebound

    return

def functions():
    """
    a dictionary of functions you want to show up + help for said function
    you can also use folders by doing a nested(?) dict inside of a key
    an example config

    {
    "cow": "moo", # this will show up on the main screen
    "foo": { # the folder itself where you can put functions
       "bar": "foo" # this function will show up in the folder its nested in
    }
    "moo": "cow", # you can put functions infront of a folder or something
    }

    you cant go folder in folder as of right now
    """
    return {
        "hello": "hello world" # will show up in the main screen
    }
```

- canvas = PIL canvas; draw images and text and boxes and spheres n stuff here
- display = the display itself to write to
- image = the compiled image; no real use other than flipping it
- GPIO = rpi.gpio; used for calling checkIfKey, waitForKey, getKey