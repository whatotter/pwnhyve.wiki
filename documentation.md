# core.SH1106.screen
<details>
<summary><code>class usbRunPercentage(draw, disp, image, flipped=False)</code></summary>

usually used for usb payloads (hence the name), but is basically a screen console with a percentage on the right side  
to use, initiate the class (`a = usbRunPercentage(draw, disp, image)`) and then do .start() (`a.start()`)  
to exit, just do `a.exit()`

### `usbRunPercentage.start()`
starts the screen writing daemon (this will undergo a rewrite, but you don't have to worry about that)
since this is blocking, it's best to run it in another thread

### `usbRunPercentage.update()`
force update the screen, including the percentage  
you shouldn't have to worry about running this

### `usbRunPercentage.exit()`
hmmmmmmmmmmmmmmmmmmmmmmmmmm

### `usbRunPercentage.addText(string:str)`
add a string to the console, automatically updating the screen

### `usbRunPercentage.clearText()`
clear the text on the screen (oh really), automatically updating the screen

### `usbRunPercentage.setPercentage(percent:int)`
set the percentage as an integer, also automatically updating the screen
</details>


<details>
<summary><code>class screenConsole(draw, disp, image, flipped=False, autoUpdate=True)</code></summary>
a screen console (wow!)

# to use, initiate the class (`a = screenConsole(draw, disp, image)`) and then do .start() (`a.start()`)  
# to exit, just do `a.exit()`

### `screenConsole.start()`
same as `usbRunPercentage.start()`, automatically updating the display  
is also blocking so should also be run in another thread

### `screenConsole.update()`
force update the screen - don't worry about this

### `screenConsole.exit()`
hmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmmm

### `screenConsole.addText(string:str)`
add a string to the console (same as `usbRunPercentage`)

### `screenConsole.clearText()`
yeah

</details>

### `waitForKey(GPIO, debounce=True)`
wait for the user to enter a key on the display, and then return the pin  
enabling debounce is highly recommended

### `checkIfKey(GPIO)`
check if a key is pressed, and return `True` if there is a key being pressed  
if there isn't a key being pressed, return `False`

### `getKey(GPIO)`
similar to `checkIfKey`, except this returns the key pin when there is a key being pressed  
again, if there isn't a key being pressed, return `False`

### `showImage(disp, directory)`
show a bitmap image to the screen (wow!)  
the bitmap image is not resized, so it's best to make sure the bitmap image is B/W and 128x64

### `fullClear(draw)`
draws the entire screen with a black rectangle, clearing it for you to draw text again  
very very useful for drawing new frames

### `screenShow(disp, image, flipped=False, stream=False)`
one of the most vital functions in pwnhyve - this shows the buffered image and writes it to the screen and the stream  
if you don't want your frame to be sent over the remote control stream, set `stream` to `False`

### `enterText(draw, disp, image, GPIO, flipped=False, secret=False)`
spawns a tiny keyboard for the user to enter text - useful for asking user input  
if the text the enter uses is sensitive (password, api key,) you should set `secret` to `True`
still heavily WIP fyi  
returns the string the user set  

### `menu(draw, disp, image, choices, GPIO, flipped=False, caption=None, disableBack=False)`
also one of the most vital functions in pwnhyve  
this asks the user to select a choice from a list of choices (that you give to the function), returning what the user chose  
if you need to set context for it/a caption, set the `caption` kwarg to a string  
if the user should not be able to get out of the menu, put `disableBack` to `True` - there should be **ZERO** occasions where the user should be locked in, but it's just in case

# core.utils
yeah pretty much one variable that's useful here
## config
the config dictionary, set by `config.toml`
