unfortuantely due to oled screens having way more functionality than an HTML text panel, HTML plugins are confined to a console box  
while i have the idea of making a virtual oled screen, i am very dumb and slow in doing HTML so i will not be doing that until i learn more

making a plugin is easy due to my (too) halfassed plugin system  

```py
import socket
from core.controlPanel.pManager import pluginManager

exitThread = False

def test(ipTuple):
    global exitThread

    unixSock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    exitSock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

    a = pluginManager(unixSock, exitSock, unixTuple=ipTuple[0], exSock=ipTuple[1])

    # do ur plugin stuff here

    a.send("hello world!")
    a.send("how was your day?")

    response = a.recv()

    a.send("you entered: {}".format(response))

    print("reply: {}".format(response))

    # exit everything - once plugin has ended, do this

    a.exitPlugin()

def functions():
    return {
        "test": "test"
    }
```

how it works - artists rendition  
![image](https://user-images.githubusercontent.com/42103041/231309706-1914e900-9fd6-4569-8e1f-0575d03b84e3.png)


<details>
<summary><b>
modules i made for this
</b></summary>

all of these are in a pluginManager object - do `a = pluginManager(unixSock, exitSock, unixTuple=ipTuple[0], exSock=ipTuple[1])` in your code

***

### send
```py
# send stuff to the user
# shows up after 1-6 seconds
a.send("hello")
# returns None if successful, False otherwise
```

### recv
```py
# basically just input()
# asks for data from the user
a.recv(buffer=1024)
# returns input from user, which is a string
```

### exitPlugin
```py
# terminates sockets and closes peacefully
# use this to close, or else something will error and die
a.exitPlugin()
# returns None
```

</details>