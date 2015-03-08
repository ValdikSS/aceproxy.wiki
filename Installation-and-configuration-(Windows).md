### Installation
This article assumes you have Ace Stream installed.

[Python 2](http://www.python.org/), [gevent](http://www.gevent.org/), [psutil](https://pypi.python.org/pypi/psutil/) are **required** dependencies and VLC is an **optional** (yet highly recommended) dependency. We use VLC only **for streaming purposes**, it is not required to watch streams using VLC only. You will head 2 issues without VLC: Ace Stream sends video data unevenly and most video players (like that in Smart TVs) may buffer it a lot or even drop connection, and the second issue is multiplexing. You can't watch one stream with 2 cients simultaneously without VLC. So it is highly recommended to use VLC. To work with GitHub you need [Git](http://git-scm.com/), or you can just download ZIP archive with "Download ZIP" button.

Install these packages from your repository:

**Download and install**:

[Python 2](http://python.org/download/) (32-bit version), [gevent](http://www.lfd.uci.edu/~gohlke/pythonlibs/#gevent), [greenlet](http://www.lfd.uci.edu/~gohlke/pythonlibs/#greenlet), [psutil](https://pypi.python.org/pypi/psutil/) and [VLC](http://www.videolan.org/vlc/download-windows.html) (optional). VLC 2.1 has a bug on Windows, use VLC 2.0.8 or older.

Now clone AceProxy repository:

`git clone https://github.com/ValdikSS/aceproxy.git`

Or download ZIP archive.

You will have a folder named "aceproxy". If you want to update proxy, you run `git pull`. For more information about Git, read [Git Book](http://git-scm.com/book)
### Configuration
All the settings are stored in **aceconfig.py** file. **By default, it is configured to run without VLC**. If you don't plan to use it, it should work fine with default settings.

**To use with VLC** you should set option:

`vlcuse = True`

It is recommended to set these too:

`videodelay = 0` `videoobey = False` `videopausedelay = 0`

If you're experiencing lags in 20 seconds after start, configure `videoseekback`
### Running proxy
Before you start the proxy, you should start VLC with telnet-interface, if you use it. Ace Stream will start automatically.

It is recommended to start VLC with this command:

`vlc.exe -I telnet --telnet-password admin`

`vlc.exe -I telnet --clock-jitter -1 --network-caching -1 --sout-mux-caching 2000 --telnet-password admin`

Then run proxy:

`python acehttp.py` or double-click on acehttp.py

If you see `INFO HTTP: Server started.`, everything is working fine!

Read next: [Using AceProxy](https://github.com/ValdikSS/aceproxy/wiki/Using-proxy)