# USB MIDI Key

STM32F103 board based USB MIDI key device. The MCU STM32 is equipped with USB hardware. It has a low cost:

http://ali.onl/9Rw

Evaluation board includes a Micro USB connector. The microcontroller is powered by USB. Programmed microcontroller, when connected, it appears in the device list as a MIDI device.

![USB MIDI](https://habrastorage.org/files/84e/27f/dc8/84e27fdc821b4914bf07c5ab1d1377ee.jpg "USB Midi device")

# Hardware of KEY

Button connected to GPIOA - GPIO0. Device generate MIDI messages for host.

# Build

`make bin`

# Flash

Flash by st-utils

`st-flash write usbmidi.bin 0x8000000`
