<div align="center">

# `t_` termi

### Your whole server fleet, from any browser.

A mobile-first dashboard for running many servers over SSH from one place:<br>
real terminals, a coding agent on every box, and live fleet health. Installs to your phone as a PWA.

![node](https://img.shields.io/badge/node-20+-52d9ff?style=flat-square&labelColor=0a0a0c)
![pwa](https://img.shields.io/badge/PWA-installable-52d9ff?style=flat-square&labelColor=0a0a0c)
![backends](https://img.shields.io/badge/sessions-tmux%20%7C%20screen-52d9ff?style=flat-square&labelColor=0a0a0c)
![agents](https://img.shields.io/badge/agents-Claude%20Code%20%7C%20Cursor%20%7C%20opencode-52d9ff?style=flat-square&labelColor=0a0a0c)
![license](https://img.shields.io/badge/license-MIT-52d9ff?style=flat-square&labelColor=0a0a0c)

[Quick start](#-quick-start) · [Features](#-features) · [How it works](#-how-it-works) · [Security](#-remote-access--security) · [Configuration](#-configuration)

<br>

<img src="docs/screenshots/scifi-desktop.png" alt="termi analytics view in the sci-fi skin, desktop" width="74%">
&nbsp;
<img src="docs/screenshots/scifi-phone.png" alt="termi analytics view in the sci-fi skin, phone" width="21.5%">

</div>

<br>

## ⚡ Quick start

```bash
git clone https://github.com/arshadkazmi42/termi.git
cd termi
bash deploy.sh
```

`deploy.sh` detects your OS and architecture, installs what is missing (Node, PM2, screen, build tools, optionally cloudflared) and starts termi under PM2. It asks four things:

| Prompt | Example |
| --- | --- |
| Work directory for the agent | `/root/workspace` |
| Auth token | a long random string |
| Port | `3619` |
| Remote access | Tailscale / Cloudflare / none |

Open `http://YOUR-SERVER-IP:3619`, enter the token, and you are on the dashboard.

> [!IMPORTANT]
> Choose a strong `AUTH_TOKEN`. It is the login gate **and** the key that encrypts your stored SSH secrets.

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🛰️ Fleet dashboard
Every server on one screen, each with a live status dot, session chips and load. Search the fleet, tap a card to jump in.

</td>
<td width="50%" valign="top">

### 🖥️ Real terminals over SSH
A full xterm attached to any `tmux` or `screen` session. Mobile key bar, scrollback history, split panes, full-screen mode.

</td>
</tr>
<tr>
<td valign="top">

### 🤖 Agent chat per server
Talk to Claude Code, Cursor Agent or opencode running *on that box*. Each server keeps its own conversation.

</td>
<td valign="top">

### 📈 Analytics and uptime
CPU, memory, disk and uptime per server, continuous uptime-% tracking and a timeline of downtime incidents.

</td>
</tr>
<tr>
<td valign="top">

### 🔔 Idle notifications
Watch a session and get a push when its output goes quiet: the agent finished, or is waiting on a permission prompt.

</td>
<td valign="top">

### 📎 File transfer
Attach files up to 100 MB to a session or chat, and download files up to 2 GB, streamed straight from the server.

</td>
</tr>
<tr>
<td valign="top">

### 🔐 Secure by design
SSH keys and passwords are encrypted at rest with AES-256-GCM. Host keys are pinned on first connect.

</td>
<td valign="top">

### 🧩 Nothing to install on targets
One hub connects out to the rest. Target servers need only `sshd` plus `tmux` or `screen`.

</td>
</tr>
</table>

**Send to…** hands text from one session to another, across servers: a terminal selection or an agent reply is staged on the session or chat you pick, and goes only when you press send there. An optional source label tells the receiving agent the text came from another session.

Every view has its own URL and every control is a real labelled link, button or input, so browser agents and assistive tech can drive termi reliably.

## 🎛️ Two skins

termi ships with a quiet classic look and an opt-in sci-fi interface. Switch from the header menu (`⋯` → **Interface**).

| Classic | Sci-fi |
| :---: | :---: |
| <img src="docs/screenshots/classic-desktop.png" alt="Classic skin"> | <img src="docs/screenshots/scifi-desktop.png" alt="Sci-fi skin"> |

The sci-fi skin adds arc gauges, a live load trace, a latency readout and clock, a boot sequence, and a whole-UI colour shift to red when the link to the hub drops. Three menu settings shape it:

| Setting | Options | What it does |
| --- | --- | --- |
| **Interface** | `classic` · `scifi` | Chooses the skin |
| **Effects** | `auto` · `full` · `lite` | `auto` keeps ambient motion on desktop and only one-shot animations on touch devices. `lite` turns motion off |
| **Interface sound** | `off` · `on` | Short tones for taps, navigation, send and alerts |

The terminal itself is never overlaid: effects stop at the terminal view so text stays crisp.

## 🧭 How it works

```mermaid
flowchart LR
    A["📱 Phone / laptop<br/>termi PWA"] <-->|"HTTPS + WebSocket"| G["Cloudflare Access<br/>(email / Google)"]
    G <--> H["Hub server<br/>Node + Express + socket.io"]
    H <-->|"node-pty"| L["this server<br/>(the hub itself)"]
    H <-->|"SSH"| S1["Server A<br/>sshd + tmux / screen"]
    H <-->|"SSH"| S2["Server B<br/>sshd + tmux / screen"]
```

Browsers cannot open raw SSH, so the SSH happens on the hub. The hub holds your server list and encrypted keys, keeps a pooled SSH connection per target, and streams terminals and command output back over WebSocket. The hub's own box is always available as **this server**, with no SSH involved.

> [!WARNING]
> The hub holds credentials to your whole fleet. Run it behind Cloudflare Access or an equivalent gate, and never expose it raw.

## 📋 Requirements

- A Linux server to act as the hub. Any small VPS works.
- Node.js 20+ (the deploy script installs it if missing).
- `tmux` and/or `screen` on every box you manage.
- Optional: Claude Code, Cursor Agent CLI and/or opencode on any box where you want the chat tab.

## 🗂️ Using termi

### Adding servers

On the dashboard, tap **+ add server** and fill in name, host, user and port. Authenticate with either:

- **SSH key**: pick a stored key or paste a new private key, with an optional passphrase. Manage keys on the **SSH keys** page (`#/keys`).
- **Password**: stored encrypted, also used for keyboard-interactive prompts.

Nothing is copied to the target. A server with no sessions gets a `"<name>.terminal"` session automatically, so there is always a shell to open.

### Views

| View | URL | What you do there |
| --- | --- | --- |
| **Dashboard** | `#/servers` | See the fleet, search, add, edit and remove servers |
| **Sessions** | `#/srv/<id>/screens` | List a server's sessions, create with **+ new screen**, rename with **✎** |
| **Terminal** | from a session | Work in a live session that keeps running when you leave |
| **Chat** | `#/srv/<id>/chat` | Talk to the agent on that server |
| **Analytics** | `#/analytics` | Fleet summary, per-server load, uptime % and recent incidents |

### Terminal tips

- **Select text**: long-press and drag on touch (plain mouse drag on desktop). Lifting your finger copies the selection.
- **copy** in the key bar copies the selection, or the whole visible screen.
- **send to** in the key bar stages the selection, or the visible screen, on another session or agent chat on any server. Review or edit it there, then press send.
- **hist** opens the session's scrollback (10 000 lines by default) as plain selectable text, including output printed while you were away.
- **🔔** in the header watches the session and notifies you when it goes quiet. Push needs HTTPS; on iOS, add termi to the home screen first. Without push you still get an in-app toast and beep while the page is open.
- **⚡ opencode** opens a direct terminal for full-screen apps. See below.

<details>
<summary><b>tmux and screen, chosen per session</b></summary>

<br>

termi detects which multiplexer owns a session and drives each one natively, so existing `screen` sessions keep working untouched.

New sessions default to `tmux` because it carries 24-bit truecolor through intact. GNU screen 4.x downconverts truecolor to a dim 16-colour approximation, which makes coloured CLIs and agents look washed out. Boxes without tmux fall back to `screen`.

termi's tmux runs on its own private socket (`tmux -L termi`), so it never touches a tmux server you run yourself.

</details>

<details>
<summary><b>Full-screen apps and the direct terminal</b></summary>

<br>

A normal attach deliberately strips the *alternate screen* so xterm.js keeps mobile-friendly scrollback. Full-screen apps such as opencode, vim and htop still fit your display: termi sets the window size explicitly, because plain `screen -A` gives up as soon as a window has two displays attached.

For apps that need to take over the whole screen, the **⚡ opencode** button runs them in a persistent `tmux` session with the alternate screen and mouse passed through, exactly like a local terminal. Add more apps with `TERMI_DIRECT_APPS`.

</details>

<details>
<summary><b>Sharing a session with a laptop</b></summary>

<br>

A laptop attached to the same `screen` session at the same time sees the phone-sized layout until it re-fits with `Ctrl-A F`.

</details>

## 🔒 Remote access & security

For access from anywhere, put the hub behind **Cloudflare Tunnel + Access**:

1. Create a named tunnel pointing your subdomain (for example `termi.example.com`) at `http://localhost:<port>`, and run it.
2. In **Cloudflare Zero Trust → Access → Applications**, add a self-hosted app for that subdomain.
3. Add a policy: **Allow → Include → Emails →** your address. Choose **One-time PIN** (no setup) or **Google** as the login method.
4. Set `HOST=127.0.0.1` so `http://SERVER-IP:PORT` cannot bypass the gate.

The URL is then gated by your email before a request reaches termi, with the auth token as a second layer.

| Property | Detail |
| --- | --- |
| **Secrets encrypted at rest** | SSH private keys and passwords use AES-256-GCM with a key derived (scrypt) from `AUTH_TOKEN`. They are never sent back to the browser |
| **Host-key pinning** | A server's SSH host key is pinned on first connect. A later mismatch is refused |
| **No inbound ports on your fleet** | Only the hub reaches your servers, over ordinary SSH |
| **Nothing sensitive in git** | `data/` is gitignored |

## ⚙️ Configuration

Environment variables, written to the install directory's `.env` by `deploy.sh`:

| Variable | Default | Description |
| --- | --- | --- |
| `AUTH_TOKEN` | `changeme` | UI login token and the encryption key for stored secrets |
| `PORT` | `3619` | Port to serve on |
| `HOST` | all interfaces | Interface to listen on. Use `127.0.0.1` behind a tunnel or reverse proxy |
| `WORK_DIR` | `/root/workspace` | Directory the local agent runs in |
| `DATA_DIR` | `./data` | Encrypted registry, uptime history, push subscriptions and watch list |
| `NOTIFY_IDLE_MS` | `5000` | Quiet time after activity before a watched session notifies |
| `SCREEN_SCROLLBACK` | `10000` | Scrollback lines kept per session |
| `OPENCODE_ARGS` | empty | Extra flags for `opencode run` in the chat tab |
| `TERMI_DIRECT_APPS` | `opencode` | Comma-separated extra apps the direct terminal may run, e.g. `lazygit,btop` |
| `PUSH_SUBJECT` | `mailto:termi@localhost` | VAPID contact for Web Push. Keys are generated into `DATA_DIR/vapid.json` |
| `CLAUDE_USER` | `termi` | Non-root user to run Claude Code as when the hub runs as root |

> [!NOTE]
> State lives in `DATA_DIR`: `registry.json` holds servers and encrypted credentials, `uptime.json` holds downtime history. Back them up; they are intentionally not in git.

## 🛠️ Managing the service

```bash
pm2 status
pm2 logs agent-ui
pm2 restart agent-ui
```

termi auto-restarts on crash and survives reboots.

## 🧪 Development

```bash
npm install
AUTH_TOKEN=dev PORT=3619 node server.js   # http://localhost:3619
npm test                                   # unit + integration tests
```

```
server.js            Express + socket.io server: sessions, chat, analytics, file transfer
lib/registry.js      server and SSH-key registry, encrypted at rest
lib/remote.js        ssh2 connection pool, host-key pinning, exec/pty helpers
lib/muxer.js         tmux / screen backend selection per session
lib/screenctl.js     screen window sizing and control
lib/termfilter.js    terminal stream filtering (alternate screen handling)
lib/monitor.js       uptime and downtime tracker
lib/notify.js        idle watcher and Web Push
public/index.html    the entire PWA: dashboard, terminal, chat, analytics, both skins
public/sw.js         service worker
deploy.sh            one-shot installer (Node, PM2, screen, cloudflared)
tests/               node:test unit and integration suites
```

## 📄 License

MIT
