There are no folders in the directory tree.
The files are:

- [`acquirer.py`](acquirer.py.md) - the script to get the status of traffic congestion.
- [`arrow.gif`](arrow.gif.md) - the reference image of an arrow in the image downloaded, used by [`acquirer.py`](acquirer.py.md).
- [`config.json`](config.json.md) - the main configuration file, contains some preset values, as well as some settings one might want to change.
- [`debug.py`](debug.py.md) - the main debugging interface: very similar to [`raspi-informer.py`](raspi-informer.py.md), but instead of updating the GPIO pins (most PCs have none), the program posts the messages to `stdout`.
- [`gpio-setup.py`](gpio-setup.py.md) - the program launched by [`raspi-informer.py`](raspi-informer.py.md) in case the user forgot to choose the GPIO pins of the LEDs.
- [`LICENSE`](LICENSE.md) - the contents of the GNU General Public License, under which the program is licensed.
- [`raspi-informer.py`](raspi-informer.py.md) - the program a user might want to launch most often, as it is what sets the LEDs to their appropriate states. Designed to be used on a Raspberry Pi.
- [`README.md`](README.md.md) - the file giving the users some info on the purpose of the program as well as pointing them to this wiki.
- [`telegram-informer.py`](telegram-informer.py.md) - the program servicing a Telegram Bot that sends messages to users under some conditions (by default, when the time is 17:00 or higher and the level of traffic congestion is lower than 7). Only one such program should work at any given time, but since that program doesn't exist yet, you may launch your own.
- [`users.json`](users.json.md) - this file isn't included in the repository, but will appear if you launch the [`telegram-informer.py`](telegram-informer.py.md) program. This file stores the persistence information on the users who wished to be notified.
