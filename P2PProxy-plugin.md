### About plugin
This plugin emulates (repeats) the behavior of [P2pProxy](http://mytalks.ru/index.php?topic=5196.0) and handles almost all of requests to it.

Plugin was developed for compatibility with software and widgets that can only work with **TS-Proxy\P2pProxy**.
Some of them:
- [official Torrent-TV widget for Smart-TV](http://mytalks.ru/index.php?topic=5609.0)
- [Comfort TV++](http://tvext.ru/)
- [xbmc-addon-p2pproxy](https://github.com/const586/xbmc-addon-p2pproxy)

### Setup

For using plugin you need to have an account with VIP status on [Torrent-TV](http://torrent-tv.ru).

Write down information about your account (email and password) into plugin's configuration file **/plugins/config/p2pproxy.py**

By default P2pProxy uses 8081 port. For using with software that hard coded proxy port please change the value of *httpport* in proxy configuration file **aceconfig.py** to the needed port. But be careful and change *vlcoutport* if needed so that **it doesn't** repeat *httpport* value!

### Full list of supported commands:

- `http://127.0.0.1:8081/channels/` - channels playlist. By default it will give a playlist in XML format. Available parameters:
  - `type=m3u` - playlist in m3u format
  - `group=` - playlist of concrete group. Groups: 1-child; 2-music; 3-films; 4-sport; 5-general; 6-educational; 7-news; 8-entertainment; 9-adult; 10-men's; 11-regional; 12-religious; all-all groups
  - `filter=all|channel|moderation|translation|favourite` - all|channel|moderation|translation|favourite playlist

For example: `http://127.0.0.1:8081/channels/?filter=favourite&group=1&type=m3u`

- `http://127.0.0.1:8081/channels/play` - play a channel. Available parameters:
  - `id=` - channel ID

For example: `http://127.0.0.1:8081/channels/play?id=5462`

- `http://127.0.0.1:8081/archive/` - archive playlist. Available parameters:
  - `type=m3u` - m3u playlist (without it you'll get XML one)
  - `date=` - get archive of specified date. Format: d-M-yyyy (30-6-2014)
  - `channel_id=` - get archive of concrete channel

For example: `http://127.0.0.1:8081/archive/?type=m3u&date=30-6-2014&channel_id=17`

- `http://127.0.0.1:8081/archive/play` - play a record in archive. Streaming is by HTTP protocol. Available parameters:
  - `id=` - record ID in archive

For example: `http://127.0.0.1:8081/archive/play?id=282375265`

- `http://127.0.0.1:8081/xbmc.pvr` - XML playlist from Torrent-TV API. Needed by [xbmc-addon-p2pproxy](https://github.com/const586/xbmc-addon-p2pproxy). Without parameters.