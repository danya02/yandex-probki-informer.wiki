This is a report on the development process of this program. It is intended for the admission officers of the GoTo IoT faculty. The program was developed by Danya Generalov Michailovitch, aged 13.

## The task
The task was to make a device that would take the information on traffic congestion in Moscow and display that via a traffic light. A bonus task was to make a Telegram Bot that would send people notifications when the time was 17:00 or later and when the traffic congestion level would be lower than 7.

The document including the task also had a picture of the task already completed and deployed at Yandex's office. Here it is:

![The traffic light](traffic_light.png)

## First task (traffic light)
(Hereafter, a 7-symbol sequence in monospace font, such as `b49fd40`, indicates a short hash of a commit in the project's main repository and a number with a leading hash, such as #1, defines an issue of that number.)

The first part was the `acquire.py` script, commit `d5519c8`. At that time it worked by determining the color of a pixel in a dynamic image from Yandex's servers. This one, to be exact:

![Traffic congestion, as defined by Yandex](http://info.maps.yandex.net/traffic/moscow/tends_200.png)

It still uses that very image.

(FYI, I used that method solely because I didn't find any other way. And even if I did, I think I'd have used this one, since if there's a simpler method, that'd ruin the whole point of the task!)

Then I created the `config.json` file, containing all the variables, such as color, URL and pixel to be checked. It was `e642c2b` then. By doing that, I introduced a bug, #2, which I then fixed with `637a377`. I also made some platform-independence functions, in `63010e4`, which was kinda dumb, considering that, running on a Raspberry Pi, the system will *always* be Linux. The commits ranging from `25bd55e` to `34003cc` were bug fixes, and the last one became a release, `v0.1.0`. There was also #3, which required that the user set the GPIO pins by manual editing of the JSON file. I fixed that one in `50cf164`. And the final version of this task was done in `52be3b9`, release `v1.0.0`. I didn't make any improvements on this task afterwards, and I think that it's ready for production. (That usually means that there are zero bugs in there, but, sadly, [Lubarsky's Law of Cybernetic Entomology](http://catb.org/jargon/html/L/Lubarskys-Law-of-Cybernetic-Entomology.html) applies here, and especially to my programs.)

## Second task (Telegram bot)
I started working on the second task while working on the first one. The first difficulty I encountered was the one that didn't allow me to start doing it at the beginning: that my algorithm doesn't allow to determine the actual level of traffic congestion, only its color code. That I documented in #1.

I briefly tried counting actual arrows, but it turned out that the more viable version would be to count the length of the line and divide it by the length of a single arrow. Immediately after this realization, I made `5a34e42`. After that, making `1dff85d` was quite trivial, despite my (very limited) experience in making Telegram Bots. Unfortunately, there were several bugs regarding actual message delivery, which I tried to fix by first exposing some development functions in `2478f49`, `01569f3` and `003e741`. After that, I made incremental changes, ranging from `ff17e8e` to `efda675` and ending with an (erroneous) release v1.1.0 and a fix to that one in v1.1.1. To my best knowledge, there are no bugs left, but, then again, see the note above on the 'zero bugs'.

## Conclusions
While I was working on the project, I came to several conclusions:
- That it is extremely unlikely for one person to know all of [pygame](http://pygame.org/).
- That the developers at [Yandex](http://yandex.ru/) should release more of the internal APIs for external use.
- That if I ever have a similar task, I will *definitely* want to learn how to use a computer-vision library.
- That attempts to make a program that uses GPIOs without knowing the exact hardware setup one is developing for is kind of pointless.
- That a development process will *never* succeed if the developer is trying to develop without testing that which he develops.

## Used technologies
- [Python](https://python.org/) and several modules written in same:
 - Several builtin modules
 - [pygame](http://pygame.org/) for image-processing
 - [python-telegram-bot](https://python-telegram-bot.org/) for sending messages to Telegram
 - RPi.GPIO for the control of GPIO pins (see Raspberry Pi, below)
- [Raspberry Pi](https://raspberrypi.org/) as the target platform for the traffic light subproject
- [Telegram](https://telegram.org) as the target platform for the messenger bot subproject
- [Atom](https://atom.io/) as the text editor
- [GNU/Linux](http://gnu.org/) as the development and intended-use platform
