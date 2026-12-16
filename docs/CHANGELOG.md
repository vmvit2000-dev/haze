# Development log

**English** · [Русский](CHANGELOG.ru.md)

About 220 changes on the main branch from December 4 to December 16, 2026. Each one is described so that it makes sense without the code: what broke or was missing, why, and what was done. Below is everything that changed the app, day by day; internal reports and drafts are left out.

## December 16

### The "haze" look and a choice of colours

Haze means a light mist, and the window now hints at it. Behind the connection status three layers of haze drift slowly: almost still while disconnected, moving while connecting, and clearing once the channel is up. Next to the theme setting (dark, light, following Windows) there is now a colour choice: ten palettes and the previous "Classic". Each card shows the palette the way the window will look. Button text contrast is checked for every palette at build time. With "reduce motion" on in Windows the haze stands still.

### New name: Haze

The app, its protocol and its server are now called Haze. Nothing needs reinstalling: the update carries over settings and subscriptions, old links open as before, and the update server switches to the new name by itself.

### Updates from a shared server, and moving it without new builds

All clients can update from one server. The list of its addresses is signed with the same key as the releases, so it cannot be forged. If the server moves, it is enough to add the new address and publish the release again: clients learn the address by themselves, no new builds needed. If the update server disappears altogether, the client takes the update from the server it is connected to. Groundwork is laid for a backup server for when no channel comes up at all.

### Window: app icons and a separate "Programs" window

In the rules panel each app is now one line: its Windows icon, its name and a route label. Switches, paths and remembered addresses moved into a separate window on top, together with the list of running programs and one search across both lists. Adding an app no longer closes the window, so several can be picked in a row. Right after release the icons did not show: the window's security policy did not allow embedded images. Fixed the same day.

### Installer: do not replace a loaded driver of the same version

Reinstalling over a running version stopped with "access denied": Windows keeps the network driver loaded. The file is no longer overwritten unconditionally — only when a newer version comes out, and then at the next restart.

### Leak protection did not turn on

The Windows filter accepts rule priorities only from 0 to 15, and one rule got 16: the whole set was rejected, and the window honestly said "did not turn on". Priorities were shifted into the allowed range in the same order; a new test checks every rule.

## December 15

### Client updates from the window

The client checks for a new version by itself, shows what changed in it, downloads the installer and verifies its signature before running it. The administrator can withdraw a faulty version: clients will not install it.

### Release tool

A separate program for the administrator: sign a release, pick the servers and publish the update — in one window, with or without Docker on the server. Update delivery on the server runs apart from everything else, with minimal rights. Without Docker the service at first could not read its certificate; now the system hands it to this service only.

### Apps outside the channel remember their addresses

An app set to "outside the channel" could still go into the channel via addresses the window did not know yet. Its addresses are now remembered as it runs and go direct from then on.

### Monthly traffic counter

The window counts how much went through the channel and how much went direct, and warns when the server plan's limit is near.

### Resilience

A fallback way to look up addresses when the main one does not answer; gentler timeouts; a stalled channel is recognised again, and every channel switch is logged with its reason.

### Analysis of a player's report

From an in-game complaint: ping to game servers, direct sites without a loop, rules applied without reconnecting, and a higher limit on the number of rules.

### Diagnostics for users

One script builds a support report with logs and hides IP addresses in it by itself.

## December 14

### A slow channel after a failure

A channel that failed once was considered bad for too long. The penalty now expires and resets, and logs no longer grow without bound: old parts rotate out.

### Direct sites in "Whole computer" mode

Some sites set to "direct" looped inside the adapter and did not open. Their addresses now leave past the adapter.

### Route choice: "Auto" and "Manual"

A switch above the route list: in manual mode the app does not change the channel by itself.

### Your own server in a Docker container

The server side can be installed into a container straight from the client, next to other services on the server; ports are kept on reinstall. A watchdog restarts the Haze protocol if it stops answering.

## December 11

### Windows installer

One setup file: the app, everything it needs and shortcuts, with no one else's keys or settings. Uninstalling can also erase settings if chosen; a warning when disk space is low.

### Main window: what works, how and where

Below the status you can see how traffic goes (direct or through an intermediate server), where it exits and over which protocol. "Not set up" cards tell you what is missing.

### A chain of servers from one window

The intermediate server (jump) and the target are set up in one card. Through the jump you can manage the target server: update, restart, reinstall. Third-party servers on common protocols can be connected too.

### Server maintenance from the window

A server screen with tabs: services, their logs and restarts, containers, cleanup, reboot. A leak check right from the window.

### Subscriptions

The subscription link is visible and can be copied, the active one is marked. Sign-in to your own server is by key, with no password after the first time.

## December 10

### Jump: a chain through an intermediate server

If there is no direct path to the server, traffic can go through another server. Setup and rules take one command or a three-step wizard in the window with a path map; access only from allowed addresses, and rules survive a reboot. "Through jump" mode: auto, always or never.

### Restart without a leak

The engine behind the adapter restarts in one second instead of fifteen, and no traffic slips past the channel meanwhile.

### Recovery after drops

No more than once a minute, and a stop after four drops in ten minutes, so it does not spin in vain. If leak protection did not come up, a warning shows on the main screen.

### Build with the engine inside

The app ships with a verified version of the network engine: the user does not need to download anything else.

### Route search

Search and "Recent" when there are more than eight routes.

## December 9

### Games and calls keep the channel

The Haze-UDP protocol — our own transport for games and voice, with fast recovery.

### Server protocols as checkboxes

Which protocols are on at the server is shown and changed with checkboxes — from the command line and in the "Your server" window.

### Administrator sign-in to the server

SSH access to the server through Cloudflare Tunnel: the SSH port is not open to the internet, and the window signs in through the tunnel by itself.

### Clear error codes

Wrong login or password, an empty field, a timeout — each error has its own code and a clear message instead of "unknown error".

## December 8

### "Whole computer" mode, refinements

The local network, printers and network devices stay out of the channel; routes are set in two phases; failed channels are re-checked sooner; the server checks itself on a partial failure.

### Leak protection with the Windows filter

Until the channel is up, the Windows filter lets no traffic out. Deleting subscriptions and a list of issued subscriptions on the server.

### Haze is gentler on the network

Connections open with a pause and a small pool, retries are rarer. Spare ports and a backup path through a CDN.

## December 7

### Choosing a channel by stability

A channel is chosen not only by speed but by how steadily it answers. "Whole computer" mode got routing rules, a no-channel mode and handover when the network changes.

### Error code registry

All errors got codes — the same in the window, the log and the command line; personal data in logs is hidden.

### Two-phase start

The adapter comes up only after the channel is checked, and channel probes no longer depend on the engine's DNS.

## December 5–6

### Our own protocol — five stages in a day

Our own session core with Noise-based encryption, streams, a connection pool, retries, QUIC and CDN modes, links in subscriptions, the server. Then limits against resource exhaustion and UDP over the session.

### "Whole computer" mode by default

All of the computer's traffic goes through the channel, with no console windows flashing; DNS answers through the channel.

### Version check and server updates from the window

The window compares its version with the server's and updates the server with one button.

### Your own server by IP, login and password

The window connects to a clean server by itself, checks it and sets it up; there is a manual mode and a skip.

### New protocols and the look

XHTTP and Shadowsocks-2022 in the client, on the server and in the window. Dark, light and system themes, diagnostics with charts.

### Small things that got in the way

A dead channel picked by hand no longer drops the connection; "Disconnect and quit" in the tray always closes the app; a warning if another client of the same kind is running on the computer.

## December 4

### First version

A client with channel choice and site rules; the server core: users, devices, keys, subscriptions; server installation on a clean VPS with one command — including straight from Windows.

### Window and tray icon

The first window: status by colour, a route line, route choice in one list. Several subscriptions.

### Traffic splitting

Rules for apps, sites and IP addresses; a site remembers its addresses.

### Diagnostics

A command and a panel in the window: what gets in the way of the connection and how to fix it.
