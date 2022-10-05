
Your Muon Pico comes with CircuitPython pre-installed, that means is incredibly easy to start writing and running your own programs. With Circuitpython it's possible to write and execute python scripts without compiling, simply by editing the `.py` files inside the Muon. 

Note: if for some reason CircuitPython does not work or needs to be updated cheek out the [CircuitPython](https://github.com/CaosLab/muon-pico/wiki/CircuitPython) section.

When you connect your Muon Pico to your computer via USB, your computer will see it as a familiar USB flash drive with a few files and folders inside. Something like this: 

img: usb 

# Blink LED
A blinking LED is the classic first example of embedded development. Fortunately the Muon Pico comes with a built in programmable LED (it is located beside the reset button), that means you can start testing your CircuitPython skills right away. For our proposes the only file we are interested is `code.py`.  You can open this file in a spatialized editor like [Thonny](https://thonny.org/), or your favorite code editor like VS Code. 

```Python
"""Example for Pico. Turns on the built-in LED."""
import board
import digitalio
import time

led = digitalio.DigitalInOut(board.LED)
led.direction = digitalio.Direction.OUTPUT

while True:
    led.value = True
	time.sleep(0.5)
	led.value = False
	time.sleep(0.5)
```

If you save this, now the LED in your Muon Pico should be blinking.

If you know any Python I'm sure this seems familiar. But there are some extra considerations. For starters CircuitPython lives inside your Muon Pico not inside your computer, therefore any libraries and code you want to use in your script needs to be inside the Muon. Just like good old Python, CircuitPython comes with some super useful libraries out of the box, for example `digitalio`. 