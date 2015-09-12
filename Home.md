Welcome to the promicro-joypad wiki!

As of today (12th Sept 2015), I have a debugged and tested version up and running on a nice Defender control panel for use on MAME. The packet rate is every 5 milliseconds which I thought was a bit fast but the USB drivers seem quite happy on my Debian laptop here at home and my Windows 7 desktop at work.

Anyone who wants help beyond what I get around to writing here, just ask and I'll do my best to point you in the right direction. 

So what we have is a source of really cheap microcontroller boards from China that are clones of the Sparkfun Pro Micro using the ATMEGA32U4. These can be obtained quantities of 10 for £2.35 each which is pretty astonishing. This is an open design contender to replace the now hard-to-obtain Minimus USB as the basis of a USB joystick for use in MAME cabinets or what have you. BTW, I wrote a similar USB joystick for the Minimus but that was in AVR C and assembler and it took me ages to get working. This one is written in the Arduino IDE (effectively C++) and took a couple of hours. I had to learn a bit about USB descriptors and copy other people's examples and that was pretty rewarding stuff. Currently to get things working we need to edit a couple of files in the Arduino core (HID.cpp and USBAPI.h - compare with those in the repo).

The board gives us 16 digital inputs and I use 4 for the joystick leaving 12 for buttons. The USB packets have a 4 byte payload which is fired off every 5ms after a little bit of debouncing (see deb.cpp/deb.h).

