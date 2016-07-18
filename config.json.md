# `config.json` - the main configuration file
This file contains settings for the  `*.py` programs. It's a JSON file, and it contains several settings that an advanced user might want to change. The list of settings that it contains is as follows:

- `url` - the URL pointing to the image that contains info on the traffic status.
- `pix` - the coordinated of a pixel that is compared to several `colors`, below.
- `update-sec` - the interval with which to test the current traffic state.
- `debug` - whether or not display some information which [you are not expected to understand](http://www.catb.org/jargon/html/Y/You-are-not-expected-to-understand-this.html).
- `pins` - the information on the GPIO pins that `raspi-informer.py` uses.
 - `red` - the number of the pin that is connected to the red LED.
 - `yellow` - the number of the pin that is connected to the yellow LED.
  - `green` - the number of the pin that is connected to the green LED.
 - `common-cathode` - whether or not the LEDs are turned on if the pin with which they are connected to the Raspberry Pi is on or off.
- `colors` - the RGB values of the colors assumed to be red, yellow and green in the input image.
 - `red` - the RGB value of the color assumed to be red in the input image.
   - `r` - the red value of the color assumed to be red in the input image.
    - `g` - the green value of the color assumed to be red in the input image.
    - `b` - the blue value of the color assumed to be red in the input image.
 - `green` - the RGB value of the color assumed to be green in the input image.
   - `r` - the red value of the color assumed to be green in the input image.
    - `g` - the green value of the color assumed to be green in the input image.
    - `b` - the blue value of the color assumed to be green in the input image.
 - `yellow` - the RGB value of the color assumed to be yellow in the input image.
   - `r` - the red value of the color assumed to be yellow in the input image.
    - `g` - the green value of the color assumed to be yellow in the input image.
    - `b` - the blue value of the color assumed to be yellow in the input image.
