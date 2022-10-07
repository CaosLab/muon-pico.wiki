Your Muon Pico comes with CircuitPython pre-installed, that means is incredibly easy to start writing and running your own programs. With Circuitpython it's possible to write and execute python scripts without compiling, simply by editing the `.py` files inside the Muon. 

Note: if for some reason CircuitPython does not work or needs to be updated cheek out the [CircuitPytho]() section.

When you connect your Muon to your computer via USB, your computer will recognize it as a familiar USB flash drive with a few files and folders inside. Something like this: 

![img usb](https://github.com/CaosLab/muon-pico/blob/main/misc/graphics/GS_usb.png)

# Blink LED
A blinking LED is the classic first example of embedded development. Fortunately the Muon Pico comes with a built in programmable LED (it is located beside the reset button), that means you can start testing your CircuitPython skills right away. For our proposes the only file we are interested is `code.py`.  You can open this file in a spatialized editor like [Thonny](https://thonny.org/), or your favorite code editor like VS Code. 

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

Save this script, and now the LED in your Muon Pico should be blinking.

If you know any Python I'm sure this seems familiar. But there are some extra considerations. For starters CircuitPython lives inside your Muon Pico not inside your computer, therefore any libraries and code you want to use in your script needs to be inside the Muon. Just like good old Python, CircuitPython comes with some super useful libraries out of the box, for example `digitalio` and `time`. `board` in the other hand is not your typical library, but it has all the board specific information like the names of the I/O pins and extra peripherals. If you need to use external libraries you first need to put them inside the `lib` folder of your Muon. Lets see an example.

# BLE example
One of the cool things about the Muon Pico is the BLE, better known as Bluetooth Low Energy. In order to use BLE with CircuitPython we need some extra libraries. Fortunately the CircuitPython community and the wonderful people of [Adafruit](https://www.adafruit.com/)  have already made some easy to use BLE libraries. In this example we will control the built in LED via BLE with a smartphone. You will need the following libraries.

1. adafruit_ble: it has the basic functionality for BLE (advertising, connection, receiving and sending data, etc.)
2. adafruit_bluefruit_connect: it is an interface for the **Bluefruit LE Connect app** that is available in Android and iOs.

You can download the [libraries here](https://github.com/adafruit/Adafruit_CircuitPython_Bundle), in fact this library bundle comes with many more useful libraries. But for this example we are only using the ones above.

Now you can copy the libraries inside the `lib` folder of your board.
![img lib](https://github.com/CaosLab/muon-pico/blob/main/misc/graphics/GS_libs.png)

Then you can edit the  `code.py` file.

```python
import board
import digitalio
from adafruit_ble import BLERadio
from adafruit_ble.advertising.standard import ProvideServicesAdvertisement
from adafruit_ble.services.nordic import UARTService
from adafruit_bluefruit_connect.packet import Packet
from adafruit_bluefruit_connect.button_packet import ButtonPacket

led = digitalio.DigitalInOut(board.LED) #init LED
led.direction = digitalio.Direction.OUTPUT
ble = BLERadio() #init BLE
ble.name = "Muon Pico" #name your BLE divice
uart = UARTService() #init UART 
advertisement = ProvideServicesAdvertisement(uart)
led.value = False

while True:
    ble.start_advertising(advertisement) 
    while not ble.connected: # if not connected
        pass
    while ble.connected: # if connected
        if uart.in_waiting:
            packet = Packet.from_stream(uart)
            if isinstance(packet, ButtonPacket):
                if packet.pressed:
                    if packet.button == ButtonPacket.BUTTON_1: 
                    #if button 1 is pressed
                        led.value = not led.value #toggle LED On/off

```

Then you can download the **Bluefruit LE Connect app** for your smartphone, then:
- Open the app.
- Connect to your Muon Pico
- Open Controller > Control Pad

![img app](https://github.com/CaosLab/muon-pico/blob/main/misc/graphics/GS_app.png)

Now when you touch the **Button 1** you should toggle the LED on your Muon On and Off.