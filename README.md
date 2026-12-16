# Haze

**English** · [Русский](README.ru.md)

A secure-connection client for Windows: it picks a working channel by itself, switches without dropping the connection and lets no traffic out until the channel is up. Plus a server that the app installs for you in one step.

**Windows 10 / 11 · Rust · in active development · closed source**

<p>
  <img src="screenshots/main-dark.png" width="300" alt="Haze window: connected, dark theme">
  <img src="screenshots/main-light.png" width="300" alt="Haze window: connected, light theme">
</p>

*The app's interface is in Russian for now; the screenshots use example data.*

## What it does

- **Picks the channel itself.** Keeps several ways to reach the server open at once, measures them and sends traffic over the best one. If a channel stalls, it switches within seconds and logs why.
- **Its own protocol, Haze.** Designed in the project: streams, its own UDP for games and calls, and care about the number of connections it opens.
- **Leak protection.** A Windows filter lets no traffic out until the channel is up, and keeps DNS queries from slipping past it.
- **Apps and sites outside the channel.** Banking, games, the local network — by rules. Apps are picked from the list of running programs, with icons and search.
- **Your own server from the app.** A wizard installs the server side over SSH on a clean VPS, in Docker or on the host, and keeps it updated.
- **Signed updates.** The client checks the release signature and downloads the update from your own server. If the update server moves, clients learn the new address by themselves.
- **Your choice of look.** Dark, light or following Windows, and ten colour palettes.

<p>
  <img src="screenshots/idle-dark.png" width="300" alt="Haze window: disconnected, Lilac Haze palette">
  <img src="screenshots/colors.png" width="300" alt="Choosing the colour palette">
</p>

## How it works

| Your computer | Several channels | Your server |
|---|---|---|
| the Haze window and the `hazectl` service: channel choice, rules, leak protection | Haze, Hysteria2, XHTTP, Shadowsocks — a spare one always ready | `haze-server`: users, subscriptions, update delivery |

## Progress

The project started in December 2026. Every change has a detailed description: what was done and why. The full day-by-day story is in the [development log](docs/CHANGELOG.md).

| When | What |
|---|---|
| Dec 4 | First release: server core, installer, window and tray icon |
| Dec 5 | Own protocol, five stages in a day; "Whole computer" mode |
| Dec 6–8 | Channel for the whole computer, routing rules, leak protection with the Windows filter |
| Dec 9 | Haze-UDP for games and calls; secure admin sign-in to the server |
| Dec 10–14 | Traffic counter, apps outside the channel remember their addresses, analysis of a player's report |
| Dec 15 | Client updates from the window with signature checks; release tool for the administrator |
| Dec 16 | New name — Haze; the "haze" look with a choice of colours; app rules with icons |

## What's next

- **Own core** — *in progress.* The whole network path in our own Rust code, without third-party engines. First step: our protocol carries the whole computer's traffic with no outside programs. The technical specification is ready, version 1.1.
- **Mobile app** — *planned.* The same channel choice, rules and subscriptions on a smartphone. One account and one set of settings with the computer.
- **Local mode** — *planned.* Help with sites that open slowly or unreliably through your provider, right on the computer, with no separate server.

## Code and collaboration

Everything here is open except the source code: what the app does, how it is built in broad strokes and how development went, step by step. The code is the project's main asset, and how long the app keeps working depends on its details, so it is not published.

Access to the code is possible for those ready to work together:

- joint development or joining the team;
- investment in the project;
- a licence to use it in your product;
- other offers — open to discussion.

The code is shown once both sides have agreed on what each of them gets.

## Contact

Offers and questions — in [Discussions](../../discussions) or by email at **nero.dev007@gmail.com**. Writing in English or Russian is fine.

---

© 2026 nero.dev. All rights reserved: see [LICENSE](LICENSE). The texts and images in this repository may not be used without the author's written permission. Screenshots use example data.
