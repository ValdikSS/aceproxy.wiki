You should have VIP status on this site to use this plugin.

Log in to your account, open "Playlist" link, copy the URL and paste it into plugin configuration file **/plugins/config/torrenttv.py**

To get the playlist, use the following syntax:

`http://127.0.0.1:8000/torrenttv`

If your player doesn't support playlists without extension, use this:

`http://127.0.0.1:8000/torrenttv/playlist.m3u`

If your player requires playlist with `ts://`, use the following:

`http://127.0.0.1:8000/torrenttv/ts`

And for .m3u extension:

`http://127.0.0.1:8000/torrenttv/ts/playlist.m3u`