Below are various common scenarios that relate to flatpak, the distribution-agnostic app format used to install software in bog.

## Filesystem Access
Apps using the flatpak format are sandboxed by default - most only see their own data directory plus a few standard folders like the Downloads, Videos or Music folder. That's usually enough until an app needs to read something outside that sandbox, like opening a photo from a secondary drive in Firefox installed from Flathub.

### Granting access with Flatseal
Flatseal is installed by default (`com.github.tchx84.Flatseal`).
1. Open Flatseal, pick the app (e.g. Firefox).
2. Under **Filesystem**, either:
  * Toggle one of the broad presets (`All user files`, `All system files`) - simplest, but gives up most of the sandboxing benefit.
  * Or click **Other files**, and add the specific path you need, e.g. `/var/mnt/NVME1/Homework` or `/run/media/<user>/<label>`.
3. Relaunch the app for the change to take effect, if problems turn up reboot the computer.