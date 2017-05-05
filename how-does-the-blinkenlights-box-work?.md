So the blinkenlights box is one instance of rgb_led_control in the wild, it usually lives in my flat, but sometimes people borrow it...

[here's a video](https://www.youtube.com/watch?v=g44PnJM78fI)

Here is some random notes of programming it...

* it has 150 ws2801 rgb leds, arranged in a 12x12 grid
* so the last 8 leds are there, but you can't see them.
* note that because of the wires, the leds run left to right on one row, then right to left on the next row, then left to right again. so the led ids go 
```
25 26 27 28 29 30 31 32 33 34 35 36
24 23 22 21 20 19 18 17 16 15 14 13
 1  2  3  4  5  6  7  8  9 10 11 12
```
* ws2801_control is set up that it doesn't render the frame until it receives the `244` byte
 
* software is running ws2801_control.ino on an arduino, which is connected to the poorly named rasperry pi clone, the [C.H.I.P](https://docs.getchip.com). 
* so to program it, ssh into the chip with `ssh root@chip.local`, password is the default `chip`
* there are some examples in `/home/chip/led_misc` and `/home/chip/rgb_control`
* something is wrong with the ruby serial code that I don't understand. It doesn't work until you send some serial using another program, eg: the python example, then it runs fine. If anyone figures this out, let me know...
* if you need to set the wifi password, connect the chip to your computer with the usb cable, run `screen /etc/ttyUSB0` log in with `root` and `chip` as the password, then run `nmtui` (which will probably fucking segfault :-p ). it's also probably a good idea to unplug everything from the chip when you do this.

* if you want to edit the code on your local computer with sublime text or whatever, you can mount the filesystem on your own computer with `sudo sshfs -o allow_other root@chip.local:/home/chip /mnt/chip`