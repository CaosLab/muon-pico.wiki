
Originally to program the nRF52 that is the brain of the Muon Pico you need a J-Link debugger or other kind of SWD programmer. Fortunately the Muon Pico ships with a Bootloader that allows the Muon Pico to look like a flash drive to your computer. This makes it incredibly easy to flash firmware to the board.

Note: For most use cases you will not need to deal with the Bootloader at all.

The supported firmware formats are:
- CDC
- DFU
- UF2

UF2 is the most popular one. If you decide to update CircuitPython this is the file format that you will use (Check out the [CircuitPython]() section)

# Useful resources
- [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader)
- [UF2 file format](https://github.com/Microsoft/uf2)
- [Nordic nRf util](https://github.com/Microsoft/uf2)
