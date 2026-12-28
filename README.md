<div align="center">

<img src="assets/icon.svg" alt="9term" width="76" height="76">

# 9term

**A free, native Rust SSH, SFTP, S3 storage, Telnet & USB serial workspace.**<br>
Encrypted multi-cloud sync on your own storage. Live browser terminal sharing with nothing installed on the server.

[![Latest release](https://img.shields.io/github/v/release/9term/9term?display_name=tag&color=006039&label=Release)](https://github.com/9term/9term/releases/latest)
[![Platforms](https://img.shields.io/badge/macOS%20%7C%20Windows%20%7C%20Linux%20%7C%20Android-native-1b1d1f)](#install)
[![Price](https://img.shields.io/badge/Price-%240%20forever-006039)](https://9term.com/pricing.md)
[![Try in browser](https://img.shields.io/badge/Live%20Demo-9term.com%2Ftry-24292f)](https://9term.com/try)

[**Download**](https://github.com/9term/9term/releases/latest) · [**Try it in your browser**](https://9term.com/try) · [**Website**](https://9term.com) · [**Report an issue**](https://github.com/9term/9term/issues)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/terminal-light.webp">
  <img src="assets/terminal-dark.webp" alt="9term workspace: a live deploy on a production server with the SFTP file browser beside it">
</picture>

---

## Why 9term

Most SSH setups force a trade-off: pay $120/year per seat to sync hosts through someone else's cloud inside a 190 MB Electron app, or juggle PuTTY, FileZilla, Cyberduck, `tmate` and shell scripts across machines.

**9term** puts SSH, SFTP, S3-compatible storage, tunnels, snippets, Telnet and USB serial consoles into one ~18 MB native **Rust + Tauri** app for macOS, Windows, Linux and Android (iPhone & iPad coming soon). No account required. No host, tunnel or session caps.

- **Zero-drop terminal pipeline.** Streams raw bytes from Rust to WebGL with `TCP_NODELAY` and end-to-end back-pressure across a 16 MiB SSH window, so heavy `cat` or `journalctl` floods throttle cleanly instead of garbling `vim`, `htop` or `tmux`.
- **No server agents.** Inline shell history suggestions, `OSC 133` prompt jumping (`⌘↑`/`⌘↓`), SFTP `cd` tracking and live terminal sharing all work without installing anything on your servers.

---

## What you can do

### Open S3 storage right beside your servers

Browse **Amazon S3, Cloudflare R2, MinIO, Backblaze B2, Wasabi, DigitalOcean Spaces, Garage, Ceph and SeaweedFS** in the same dual-pane file browser as SFTP. Copy database dumps, logs and releases straight between an SFTP server, an S3 bucket and your laptop—large files stream in multipart chunks, and copies inside the same storage run server-side with zero egress.

- Create or delete empty buckets, paste `s3://` URIs to jump straight to a prefix, and edit remote text or config files in your local editor with auto-upload on save.
- Generate **presigned download links** (1 hour, 1 day or 7 days) and edit `Content-Type`, `Cache-Control` and storage class in Properties.
- On versioned buckets, **inspect older versions**, download or restore a previous copy, and reveal deleted files to recover them without opening the cloud console.
- Saved storages have their own sidebar page with groups and Production tags, separate from any S3 bucket you use for vault sync.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/storage-light.webp">
  <img src="assets/storage-dark.webp" alt="Dual-pane view in 9term browsing an Amazon S3 backups bucket beside an SFTP server">
</picture>

---

### Files, tunnels, splits & production safeguards

- **SFTP follows `cd`.** Change directories in the shell and the SFTP pane beside it follows automatically (even across nested `ssh` hops and `sudo`). Uploads write to a sibling `.9term-part` file first and swap atomically on completion, keeping permissions and timestamps intact.
- **Open remote files in VS Code, Zed or your default editor.** Every save uploads back, warns if the remote copy changed meanwhile, and preserves line endings. Closing a tab or quitting during active transfers asks first.
- **Split panes & multi-server runs.** Split right or down, broadcast keystrokes to multiple panes at once, or run a command/snippet across dozens of hosts in parallel with failed servers sorted first.
- **Production warnings by name.** Mark a server as Production once: its terminal carries a red indicator, and 9term lists every production host by name before split-pane broadcast, multi-host runs or one-tap saved password injection.
- **Visual SSH tunnels & parameterized snippets.** Save local, remote and dynamic SOCKS5 tunnels with auto-start, live byte counters and tab-close handoff. Save snippets with fill-in blanks (`./deploy.sh {{version:v2.14.1}}`), reachable anywhere via `⌘P` (`Ctrl+Shift+P`).

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/split-light.webp">
  <img src="assets/split-dark.webp" alt="Three split terminal panes in 9term with broadcast typing across production servers">
</picture>

---

### Share Secure Shell (SSS, Beta)

Stuck on a server or a local build? Press **Share** on any open **SSH, Telnet, USB serial or local desktop terminal** (macOS, Windows, Linux) without installing `tmate` or any binary on the remote box.

- **Any browser, no account.** Copy a ready-to-send invitation in one click; up to five teammates join from a computer or phone browser with crisp live text inside `vim`, `htop` and `tmux`.
- **Mandatory password + door code.** Every share requires a 60-bit password plus a 256-bit secret in the URL `#` fragment (never sent to Cloudflare). Guests wait for a 6-digit verification code by default, or you can opt into direct entry.
- **Co-type with attribution.** Guests watch until you allow typing. Everyone permitted can type simultaneously, one click revokes typing in the Rust core, and an in-memory log lists who ran each command at the prompt (skipping hidden password inputs).
- **End-to-end encrypted & time-limited.** Encrypted with fresh keys per connection so Cloudflare sees only ciphertext. Ends automatically after 1 hour (or 30 minutes / 4 hours), or immediately when you press Stop, lock the vault or close the tab.

---

### Sync to one cloud—or several at once

Sync your hosts, keys, identities, storages, tunnels and snippets across devices through storage you already own: **Google Drive**, **S3-compatible buckets** (AWS S3, Cloudflare R2, MinIO, Backblaze B2, Wasabi, DigitalOcean Spaces), **WebDAV** (Nextcloud, ownCloud, Synology—just paste the site address) and **secret GitHub Gists**.

- **Multi-place redundancy.** Connect several places at once (even two of the same kind). Each holds a full encrypted copy, so one service going down never holds up the others.
- **Automatic background sync.** Syncs on unlock, app focus, network return, save, and periodically; arriving changes show live without restarting.
- **Safe master password changes.** Changing your master password merges and re-encrypts your cloud copies in place instead of wiping them.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/sync-light.webp">
  <img src="assets/sync-dark.webp" alt="Multi-place encrypted cloud sync in 9term across Google Drive, Cloudflare R2 and WebDAV">
</picture>

---

### Your colors, your fonts & your keys

- **9 built-in terminal themes + your own fonts.** Switch live between 9term Default, Tokyo Night, Dracula, Nord, Catppuccin, One Dark, Solarized, Gruvbox and Monokai. Use any fixed-width font installed on your device (including Nerd Fonts on macOS) or add your own `.ttf` and `.otf` font files on desktop and phones; the built-in file editor uses the same font.
- **Flexible SSH authentication.** Works with your OS SSH agent (`SSH_AUTH_SOCK`, Windows OpenSSH named pipe, 1Password SSH Agent, YubiKey), generates Ed25519/RSA/ECDSA keys in-app, opens OpenSSH PEM, macOS PKCS#8 and PuTTY keys, and prompts once per unlock for unsaved key passphrases—including `~/.ssh/config` and jump-host keys.
- **Routers, switches & serial cables.** Built-in Telnet and desktop USB/UART serial console up to 4,000,000 baud (`XON/XOFF`, `RTS/CTS`), `Send break`, and automatic reconnect when the cable is plugged back in.
- **Automatic reconnect & 2FA.** Dropped Wi-Fi reconnects in the same tab while keeping scrollback, SFTP folder and tunnels intact. Handles TOTP and keyboard-interactive 2FA on direct hosts and multi-hop `ProxyJump` chains.

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/fonts-light.webp">
  <img src="assets/fonts-dark.webp" alt="Terminal font settings in 9term showing device fonts, added custom TTF/OTF fonts and live preview">
</picture>

---

### On your phone, the keys follow the program

Open `vim` and the shortcut row above the keyboard gets **Save**, **Quit**, **Undo** and **Find**. Open `htop` and it switches to **Find**, **Filter**, **Tree**, **Sort** and **Kill**—and adapts for `nano`, `tmux` and `less` (including `journalctl` and `git log`), even behind `sudo`.

Includes history suggestion chips, drag-to-scroll without popping open the keyboard, hold-and-drag arrow scrubbing, pinch-to-zoom, a Compose draft box, custom TTF/OTF fonts, pull-to-sync on Hosts, and clean Telex/CJK IME typing.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/m-vim-light.webp">
    <img src="assets/m-vim-dark.webp" alt="9term mobile terminal editing nginx.conf in vim with Save and Quit keys" width="290">
  </picture>
  &nbsp;&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/m-htop-light.webp">
    <img src="assets/m-htop-dark.webp" alt="9term mobile terminal running htop with Find, Filter, Tree, Sort and Kill keys" width="290">
  </picture>
</p>

---

## How 9term compares

| Capability | 9term | Termius | Tabby | MobaXterm | SecureCRT |
|---|---|---|---|---|---|
| Individual price | **$0 forever** | $0 (no sync) / $120/yr Pro | $0 | $0 (≤12 sessions) / $69 Pro | $119 (1 yr updates) |
| Account required | **None** | Required for sync & sharing | None | None | License registration |
| Architecture & Mac size | **Rust + Tauri (~18 MB)** | Electron (192 MB) | Electron (163 MB) | Windows only | Native C++ |
| Multi-cloud own-storage sync | **Drive, S3/R2, WebDAV, Gist** | Vendor cloud only ($120/yr) | Gateway / gist plugin | — | — |
| Built-in S3 object storage | **Dual-pane S3 ↔ SFTP, links & versions** | — | Third-party plugin | — | Paid SecureFX add-on |
| Live browser terminal share | **Free (SSH, local, serial) + command log** | Multiplayer (1 typist at a time) | — | — | — |
| SFTP follows `cd` & atomic writes | **Yes** | Dual-pane (manual path) | Basic popup | Windows sidebar | Separate tab |
| Production host-name guards | **Yes** | — | — | — | — |
| Post-quantum SSH (`mlkem768x25519`) | **Yes (OpenSSH 9.9+)** | — | — | — | — |
| Phone app & adaptive keys | **Android free (iOS soon)** | iOS & Android ($120/yr sync) | — | — | iOS (static keys) |

*Honest limits: if your organization requires centralized team vaults and SAML SSO today, choose Termius Team/Business. If you rely on Mosh over high-loss mobile links, choose Termius or MobaXterm (or MobaXterm on Windows for a bundled local X11 server).*

---

## Install

Download the installer for your system from the [**latest release**](https://github.com/9term/9term/releases/latest):

| System | File |
|---|---|
| macOS (Apple silicon & Intel, universal) | `.dmg` |
| Windows (64-bit) | `-setup.exe` or `.msi` |
| Ubuntu 22.04+ / Debian (64-bit) | `.deb` |
| Other Linux (64-bit) | `.AppImage` |
| Android (`arm64`) | `.apk` |
| iPhone and iPad | Coming soon |

The macOS and Windows installers are not code-signed yet, so your OS may pause them the first time. On macOS, follow the steps below. On Windows, choose **More info**, then **Run anyway**.

### First launch on macOS

macOS stops 9term the first time and says:

> Apple could not verify "9term" is free of malware that may harm your Mac or compromise your privacy.

**Why it says that.** macOS shows this for any downloaded app that Apple hasn't scanned. We don't sign 9term with an Apple developer certificate or send it to Apple for notarization yet. The message doesn't mean malware was found.

**How to open it**

1. Drag **9term** to **Applications** and open it. When the message appears, choose **Done**.
2. Open **System Settings > Privacy & Security** and scroll down to **Security**.
3. Next to the line about 9term, choose **Open Anyway**, then confirm. Your Mac may ask for your password.

The button stays for about an hour after you try to open the app; if it's gone, open 9term once more. After updating to a new version, macOS may ask again. Apple documents the same steps in [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).

**Verify the download.** Run this command and compare the hash with the SHA-256 listed next to the `.dmg` file in the [release](https://github.com/9term/9term/releases/latest):

```bash
shasum -a 256 ~/Downloads/9term_*.dmg
```

---

## Bring your hosts in 10 seconds

- **Import `~/.ssh/config`** — reads `Include` globs and multi-hop `ProxyJump` chains without choking on unknown options.
- **Import Termius CSV** — preserves nested groups and Telnet hosts; re-importing updates cleanly without duplicates.
- **Paste any `ssh` command** — pasting `ssh -i ~/.ssh/key -J jump user@host -p 2222` into the New host form fills every field in one step.

---

## Security & privacy

- **Encrypted local vault.** Set a master password on first launch to encrypt saved passwords, private keys and passphrases at rest with **AES-256-GCM** (random 96-bit nonces + AAD) using a key derived locally with **Argon2id**. Unlock day to day with Touch ID, Windows Hello, Android biometrics or a local PIN, and auto-lock after 5, 15 or 60 idle minutes while open terminals keep running. Without a master password, credentials are stored unencrypted and sync stays off. Nobody can recover a forgotten master password, including us.
- **Safe upgrades.** Before an update changes the vault schema, 9term writes a backup copy beside it (`config.sqlite.before-upgrade`).
- **Post-quantum SSH & TOFU.** Negotiates hybrid `mlkem768x25519-sha256` (NIST FIPS 203, OpenSSH 9.9+) first, verifies host key fingerprints and key-type changes on every connect, restricts `OSC 52` to write-only (servers cannot read your clipboard), and blocks SFTP path traversal.
- **Zero-knowledge sync.** Everything is encrypted before it leaves your device. 9term runs no sync servers and never receives your hosts, keys, passwords or commands.

---

## Questions, bugs & support

- **Bug reports & feature requests:** [Open an issue](https://github.com/9term/9term/issues) with your app version and OS. Issues are public, so leave out passwords, keys and real server addresses.
- **Try without installing:** [9term.com/try](https://9term.com/try) runs the real app interface in your browser with simulated servers.
- **Support the project:** 9term is $0 forever with zero features gated behind payment. If it replaces a subscription for you, optional tips are welcome on [PayPal](https://www.paypal.com/paypalme/9term).
