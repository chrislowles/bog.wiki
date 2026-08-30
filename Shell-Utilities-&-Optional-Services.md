A set of shell utilities and optional services are available in any terminal session:

| Function | What it do |
|---|---|
| `gtns` | Interactive system upgrade: runs `bootc upgrade` + `flatpak update`, with optional cleanup and reboot |
| `getmedia` | `yt-dlp` shorthand for downloading video (`-v`) or audio (`-a`) with metadata and thumbnails |
| `power` | Shorthand for reboot, shutdown, or suspend |
| `steam_shortcuts` | Lists or flushes Steam game `.desktop` shortcuts |

### Optional Service: Jackett
A rootless container definition is included for Jackett (a torrent indexer proxy). Enable it as a user service when needed (this only works per user, you must run the below command per user account):
```bash
systemctl --user enable --now jackett
```
<!-- Configuration for qBittorrent and other torrenting clients pending further explanation -->