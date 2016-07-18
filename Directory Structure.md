There are no folders in the directory tree.
The files are:

- [[[[`acquirer.py`|acquirer.py]] - the script to get the status of traffic congestion.
- [[`arrow.gif`|arrow.gif]] - the reference image of an arrow in the image downloaded, used by [[`acquirer.py`|acquirer.py]].
- [[`config.json`|config.json]] - the main configuration file, contains some preset values, as well as some settings one might want to change.
- [[`debug.py`|debug.py]] - the main debugging interface: very similar to [[`raspi-informer.py`|raspi-informer.py]], but instead of updating the GPIO pins (most PCs have none), the program posts the messages to `stdout`.
- [[`gpio-setup.py`|gpio-setup.py]] - the program launched by [[`raspi-informer.py`|raspi-informer.py]] in case the user forgot to choose the GPIO pins of the LEDs.
- [[`LICENSE`|LICENSE]] - the contents of the GNU General Public License, under which the program is licensed.
- [[`raspi-informer.py`|raspi-informer.py]] - the program a user might want to launch most often, as it is what sets the LEDs to their appropriate states. Designed to be used on a Raspberry Pi.
- [[`README.md`|README.md]] - the file giving the users some info on the purpose of the program as well as pointing them to this wiki.
- [[`telegram-informer.py`|telegram-informer.py]] - the program servicing a Telegram Bot that sends messages to users under some conditions (by default, when the time is 17:00 or higher and the level of traffic congestion is lower than 7]]. Only one such program should work at any given time, but since that program doesn't exist yet, you may launch your own.
- [[`users.json`|users.json]] - this file isn't included in the repository, but will appear if you launch the [[`telegram-informer.py`|telegram-informer.py]] program. This file stores the persistence information on the users who wished to be notified.
