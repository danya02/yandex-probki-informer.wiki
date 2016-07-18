# `arrow.gif` - a sample of an arrow in the input image
This file contains a picture of an arrow that is on the picture acquired from [Yandex](https://yandex.ru) containing the info on the current traffic congestion. Consider this image:

![Traffic congestion, as defined by Yandex](http://info.maps.yandex.net/traffic/moscow/tends_200.png)

If the traffic congestion is higher than zero (quite likely), there will be several rows of arrows. The [`acquirer.py`](acquirer.py.md) program counts the arrows in the top row, and since every arrow stands for one point of traffic congestion out of 10, this method finds out the level of traffic congestion, despite being a total [crock](http://catb.org/jargon/html/C/crock.html) and being subject to [lossage](http://catb.org/jargon/html/L/lossage.html) in cases of a future redesign.
