Original notes from Stephan Sokolow.

The canonical source for the usb api is the C# code in code.google.com/p/lcdsysinfo-driver/downloads/detail?name=LCDlibrary.zip which also includes some English code comments. It is more complete than the python library.

The wire protocol isn't complicated. It's basically just bare USB control messages with the odd bit of extra framing here and there when the device needs to take more than can be conveyed by one string and two integer fields in the raw.

Claim interface 0 on the appropriate USB device and then just send simple USB control messages. (I assume, so the device doesn't have to waste scarce processing cycles decoding a custom wire protocol)

    requestType = 0x40 to write data or 0xc0 to read it
    request = an integer indicating the function to perform (12 for 0xc0)
    buffer, value, index = used for data as appropriate
    timeout = 5000 (I assume, because the device bogs down if overloaded)

For example, set_text_background_colour() simply calls this libusb function:

    self.devh.controlMsg(0x40, 30, "", colour, 0, self.usb_timeout_ms)

An example of custom framing would be display_fan_info() where it needs to send two integers AND two color values, so the color values are encoded as a two-byte string describing indexes in a palette:

    self.devh.controlMsg(0x40, 23, chr(cpufan_colour) + chr(chafan_colour),
                     cpufan, chafan, self.usb_timeout_ms)

The device will slow down if it has to draw and process incoming packets at the same time, so you need to delay between sending messages.
