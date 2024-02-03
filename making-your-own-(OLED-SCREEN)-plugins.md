hello hi  
i am 35% done with the rewrite, but the current plugin system should (hopefully) be set in concrete  
because of that, i will now give you documentation  

to begin, **CLASSES MUST START WITH `PWN` FOR THE PLUGIN SYSTEM TO REGISTER IT, OR MUST BE NAMED `Plugin`**  

```py
from core.plugin import BasePwnhyvePlugin

class PWN_MyCustomPlugin(BasePwnhyvePlugin) # would work
class Plugin(BasePwnhyvePlugin)             # would work

class plugin(BasePwnhyvePlugin)             # would NOT work
class pwn(BasePwnhyvePlugin)                # would NOT work
class myCustomPlugin(BasePwnhyvePlugin)     # would NOT work
class ihatemylife(BasePwnhyvePlugin)        # would NOT work
```

# examples
## the most basic plugin
```py
from core.plugin import BasePwnhyvePlugin
from core.SH1106.screen import screenConsole, waitForKey

class PWNTestOne(BasePwnhyvePlugin):
    def command(self, draw, disp, image, GPIO):
        print("ok")

        draw.text((4,4), "hi", fill=0) # draw "hi" at (4,4)
        screenShow(disp, image) # show it

        waitForKey(GPIO) # wait for user to send a key
```
this draws text at (4,4), and waits for the user to send a key - simple

## folders/different classes
```py
from core.plugin import BasePwnhyvePlugin
from core.SH1106.screen import screenConsole, waitForKey

class PWNTestOne(BasePwnhyvePlugin):
    def command(self, draw, disp, image, GPIO):
        print("ok")

        draw.text((4,4), "this is plugin one", fill=0) # draw "hi" at (4,4)
        screenShow(disp, image) # show it

        waitForKey(GPIO) # wait for user to send a key

class PWNTestTwo(BasePwnhyvePlugin):
    def command(self, draw, disp, image, GPIO):
        print("ok")

        draw.text((4,4), "this is plugin two", fill=0) # draw "hi" at (4,4)
        screenShow(disp, image) # show it

        waitForKey(GPIO) # wait for user to send a key
```
the classes and functions must be named differently (well they dont HAVE to but it's better to)

i think that's about it

if you want screen documentation go to the documentation page