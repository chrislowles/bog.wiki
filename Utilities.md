A set of shell utilities and optional services are available in any terminal session:

| Function | What it do |
|---|---|
| `gtns` | Interactive system upgrade: runs `bootc upgrade` + `flatpak update`, with optional cleanup and reboot |
| `getmedia` | `yt-dlp` shorthand for downloading video (`-v`) or audio (`-a`) with metadata and thumbnails |
| `power` | Shorthand for reboot, shutdown, or suspend |
| `steam_shortcuts` | Lists or flushes Steam game `.desktop` shortcuts |

## Optional Service: aria2 Downloads

A user-scope `aria2c` daemon runs in the background (RPC-only, listening on
loopback) and starts automatically at login via `bog-downloads.service`.
It's just a download engine — nothing to toggle on or off day-to-day.

Manage it with the **bog Downloads** app, which opens
[aria2tui](https://github.com/grimandgreedy/aria2tui) in a terminal — add
downloads, watch progress, pause/resume, tune per-download options. Or run
it directly:

```
aria2tui
```

Config lives at `~/.config/aria2/aria2.conf` (seeded once, then yours to
edit). After changing it:

```
systemctl --user restart bog-downloads.service
```

Downloads land in `~/Downloads` by default.
<!-- Configuration for qBittorrent and other torrenting clients pending further explanation -->