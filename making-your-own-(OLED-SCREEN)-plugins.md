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

***
<details>
<summary><b>
quick rundown on using the pillow library 
</b></summary>


this is all just PIL - if you've never used it, heres a quick run down

to generate text:
```python
# to set a font
font = ImageFont.truetype('core/fonts/Font.ttf', 18) # font must be .ttf
canvas.text((10, 10),
 "hello world", # the text itself
 fill=0, # the color - fill=0 makes text blue, while fill=1 makes text black
 outline=255, # not really needed, idek why its here, too scared to remove it though
 font=font # the truetype font
)
```  
to make a box
```python
# to make a rectangle/box/4 sided box
x1, y1 = 30, 30 # first point (top left)
x2, y2 = 60, 60 # last point (bottom left)
canvas.rectangle((x1, y1, x2, y2), fill=1) # fill=0 makes text blue, while fill=1 makes text black
```
showing .bmp images (MUST BE BMP)
```py
bmp = Image.open('path/to/file.bmp')
# if it needs to resize, add ".resize((128, 64))" to the end of the image

image = Image.new('1', (128, 64), 255)  # 255: clear the frame       
image.paste(bmp)
```

### showing the compiled image
THIS IS VITAL FOR YOUR TEXT/STUFFS TO SHOW
```python
display.ShowImage(display.getbuffer(image))
```

</details>

***

<details>
<summary><b>
using my prebuilt modules
</b></summary>  

ALL of these expect you to add
```py
canvas, display, image, GPIO = args[0], args[1], args[2], args[3]
# OR 
draw, disp, image, GPIO= args[0], args[1], args[2], args[3]
# draw=canvas, disp=display, image=image, GPIO=GPIO
```
TO THE TOP OF YOUR DEFINITIONS

***

### waitForKey

```py
# wait for key waits for a key to be pressed - wow, i wonder what it did
# GPIO is passed in the args list - 3rd item
waitForKey(GPIO, debounce=True) # debounce=True to wait for the key to be unpressed
# returns the GPIO pin of the key pressed
```

### checkIfKey
```py
# kinda depreciated, use getKey() instead
# checks if there's a key being pressed - man i couldn't have guessed that
# GPIO is passed in the args list - 3rd item
checkIfKey(GPIO)
# returns True if theres a key being pressed, returns False otherwise
```

### getKey
```py
# get the key being pressed - man these are really hard to guess
# GPIO is passed in the args list - 3rd item
getKey(GPIO)
# returns the GPIO pin of the key being pressed, returns False if no key is being pressed
```

### showImage
```py
# shows an image (wowza) 
# args: display, path to .bmp image
showImage(display, pathtoimage)
# returns None
```

### fullClear
```py
# puts your image on a blank slate and makes everything black
# i don't think i can explain this much further
# do this before you write text you dont want in the same image as other things
fullClear(display)
# returns None
```

### menu
```py
# create a menu for selection
# give it choices, the user inputs their choice, you get it - easy
# args: canvas, display, image, your choices as a list, GPIO
menu(canvas, display, image, ["a","b","c"], GPIO)
# returns the choice the user chose
``` 

## anything i missed is either not in docs yet, depreciated, or still WIP
</details>
