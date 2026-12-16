The problem: Many cheap "RGB" keyboards have no software of their own and tie their backlight to the Scroll Lock LED. On Ubuntu, pressing Scroll Lock often does nothing, so the lights stay dark. RGB tools may not recognise these boards, and switching the LED by hand means finding the right file under /sys/class/leds, whose input number can change when you replug or reboot.

The fix: rgb is a small command-line program written in C that finds the Scroll Lock LED for you, preferring an external keyboard, and controls it directly. Type sudo rgb on or sudo rgb off, make it blink at your own speed, or have it flash a message of up to 12 characters in Morse code. Patterns run in the background, so your terminal stays free.

Good to know: It works only if Linux exposes a Scroll Lock LED for your keyboard and the backlight is wired to it. It can't change colours, and your desktop may occasionally reset the light, in which case just run the command again.
