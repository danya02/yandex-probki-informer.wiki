# `users.json` - persistence info on registered users
This file contains a list of user IDs that are to be notified by [`telegram-informer.py`](telegram-informer.py.md). It is a valid JSON file, but it basically contains the string representation of a list in Python. It is still being interpreted by the `json` module, though. Not sure why, but I'm guessing that there's a good reason.
