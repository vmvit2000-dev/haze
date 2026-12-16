# Development log

**English** · [Русский](CHANGELOG.ru.md)

219 changes on the main branch in 13 days. Each one is described so that it makes sense without the code: what broke or was missing, why, and what was done. Below are highlights from the last few days.

## December 16, 2026

### The "haze" look and a choice of colours

Haze means a light mist, and the window now hints at it. Behind the connection status three layers of haze drift slowly: almost still while disconnected, moving while connecting, and clearing once the channel is up. Next to the theme setting (dark, light, following Windows) there is now a colour choice: ten palettes and the previous "Classic". Each card shows the palette the way the window will look. Button text contrast is checked for every palette at build time. With "reduce motion" on in Windows the haze stands still.

### Updates from a shared server, and moving it without new builds

All clients can update from one server. The list of its addresses is signed with the same key as the releases, so it cannot be forged. If the server moves, it is enough to add the new address and publish the release again: clients learn the address by themselves, no new builds needed. If the update server disappears altogether, the client takes the update from the server it is connected to.

### New name: Haze

The app, its protocol and its server are now called Haze. Nothing needs reinstalling: the update carries over settings and subscriptions, old links open as before, and the update server switches to the new name by itself.

### Window: app icons did not show

Icons reach the window as embedded images, but the window's security policy only allowed images from the app itself: an empty frame showed instead of the icon. Embedded images are now allowed; an icon is shown only once it has loaded, otherwise the first letter of the name stays.

### Window: app icons and a "Programs" window for rules

In the rules panel each app is now one line: its Windows icon, its name and a route label. Switches, paths and remembered addresses moved into a separate window on top, together with the list of running programs and one search across both lists. Adding an app no longer closes the window, so several can be picked in a row.

### Installer: do not replace a loaded driver of the same version

Reinstalling over a running version stopped with "access denied": Windows keeps the network driver loaded. The file is no longer overwritten unconditionally — only when a newer version comes out, and then at the next restart.

### Leak protection did not turn on

The Windows filter accepts rule priorities only from 0 to 15, and one rule got 16: the whole set was rejected, and the window honestly said "did not turn on". Priorities were shifted into the allowed range in the same order; a new test checks every rule.

## December 15, 2026

### Release tool: the update service without Docker could not read its certificate

The certificate folder on the server is closed to everyone but the administrator, while the service runs as a separate user with no rights and failed with "Permission denied". The certificate is now handed over the same way as the key: the system service manager gives it to this service only.

### Release tool: one window from signing to servers

The administrator signs a release, picks the servers and publishes the update from one window, with or without Docker on the server.

### Client updates from the window

The client checks for a new version by itself, shows what changed in it, downloads the installer and verifies its signature before running it. The administrator can withdraw a faulty version: clients will not install it.
