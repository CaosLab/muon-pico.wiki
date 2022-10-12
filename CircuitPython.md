
[CircuitPython](https://docs.circuitpython.org/en/latest/README.html) is version of Python that runs in microcontrollers. Originally a fork of [MicroPython], a wonderful community with help [Adafruit](https://www.adafruit.com/) have extended and improve the ecosystem continuously.

Unlike Arduino, CircuitPython is not compiled but interpreted. That means it's possible to write and execute python scripts without compiling, simply by editing the `.pi`. files inside the board. This and the fact that Python has a really accessible syntax, makes CircuitPython ideal for quick prototyping and really beginner friendly.

# Programming with CircuitPython
You can program CircuitPython in any IDE or code editor. But there are some tools that can really make it easier to write, execute and debug your code. There are options for everyone:

- [Thonny](https://thonny.org/): is a minimalist beginner friendly IDE with all you need to start coding with CircuitPython including a serial compatible Shell.
- [Mu Editor](https://codewith.mu/): If you are coming from Arduino, this is the closest development experience, it includes some cool serial visualization tools.
- Code editor + Serial Shell: this is the best option for larger projects, a good starting point is to use [Visual Studio Code](https://code.visualstudio.com/) and [KiTTY](http://www.9bis.net/kitty/#!pages/download.md) Terminal.


# Updating or installing
The Muon Pico already comes with CircuitPython out of the box. But there are valid reasons for wanting to update CircuitPython to a newer or different version. The installation process is quite simple:
1. Download the `.uf2` firmware.
2. Connect your Muon Pico to a computer via USB
3. Press the reset button twice within 0.5 seconds. (The Muon will enter boot mode)
4. Copy the `.uf2` firmware to the Muon Pico

# Examples

If is your first time programming with CirquitPython check out [Getting Started](https://github.com/CaosLab/muon-pico/wiki/Getting-Started). 

### Blinking LED
```Python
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

### NeoPixel 
```Python
import neopixel
import time

leds = 6
pixels = neopixel.NeoPixel(board.D5, leds, auto_write=False)
for i in range(leds):
    pixels[i] = (0, 0, 32)
    time.sleep(0.1)
    pixels.show()
for i in range(leds):
    pixels[i] = (0, 0, 0)
    time.sleep(0.1)
    pixels.show()
```

### Advance Examples
For more advance examples check out the [Examples](https://github.com/CaosLab/muon-pico/examples) folder in this repository:

1. [Basic BLE keyboard]
2. [Smart Door]