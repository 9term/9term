<img src="assets/icon.svg" width="72" alt="">

# 9term

9term is an SSH and SFTP app for macOS, Windows, Linux and Android, and it is coming soon to iPhone and iPad. It is free, and you don't need an account.

**[Download](https://github.com/9term/9term/releases/latest)** · [Try it in your browser](https://9term.com/try) · [9term.com](https://9term.com)

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/terminal-light.webp">
  <img src="assets/terminal-dark.webp" alt="A terminal on a production server, with the files of the same folder beside it">
</picture>

## What you can do

- Work with files next to the terminal. The file panel follows `cd`, copies between two servers, and opens remote files in the apps on your computer. Each save is uploaded.
- Carry on after the network drops. 9term reconnects in the same tab and keeps the earlier output, the folder and the tunnels.
- Split the terminal, type in several panes at once, or run one command on many hosts. When one of them is a production server, 9term asks first.
- Save commands as snippets with blanks to fill in, and forward ports: local, remote or SOCKS5.
- Reach switches and routers over Telnet, or through a console cable on a computer. Both are new in 0.3.0.
- Type on a phone with a row of keys that changes with the program. In vim, for example, it has Save and Quit.

## Install

Take the file for your system from the [latest release](https://github.com/9term/9term/releases/latest).

| System | File |
|---|---|
| macOS, Apple silicon and Intel | `.dmg` |
| Windows, 64-bit | `-setup.exe` or `.msi` |
| Ubuntu 22.04 or later, 64-bit | `.deb` |
| Other Linux, 64-bit | `.AppImage` |
| Android, arm64 | `.apk` |
| iPhone and iPad | Coming soon |

The macOS and Windows apps are not signed yet, so your system may stop them the first time. On macOS, follow the steps below. On Windows, choose **More info**, then **Run anyway**.

### First launch on macOS

macOS stops 9term the first time and says:

> Apple could not verify "9term" is free of malware that may harm your Mac or compromise your privacy.

**Why it says that.** macOS shows this for any downloaded app that Apple hasn't scanned. We don't sign 9term with an Apple developer certificate or send it to Apple for that scan yet. The message doesn't mean that malware was found.

**How to open it**

1. Drag 9term to Applications and open it. When the message appears, choose **Done**.
2. Open **System Settings > Privacy & Security** and scroll down to **Security**.
3. Next to the line about 9term, choose **Open Anyway**, then confirm. Your Mac may ask for your password.

The button goes away about an hour after you try to open the app. If it's gone, open 9term again. After you install a new version, macOS may ask once more. Apple describes the same steps in [Open a Mac app from an unknown developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).

**Check that the file is ours.** Run this command, and compare the result with the SHA-256 next to the `.dmg` file in the [release](https://github.com/9term/9term/releases/latest):

```bash
shasum -a 256 ~/Downloads/9term_*.dmg
```

## Bring your hosts

Import `~/.ssh/config`, including `Include` and `ProxyJump`, or a CSV export from Termius. You can also paste an `ssh` command into the form for a new host.

## Passwords and keys

Set a master password when you first open 9term. Saved passwords and private keys are then encrypted on your device with AES-256-GCM, using a key derived from that password with Argon2. If you skip this step, they are stored unencrypted. Nobody can recover a forgotten master password, including us.

To use the same hosts on several devices, sync through storage you already have: Google Drive, an S3-compatible bucket, WebDAV or a GitHub gist. 9term encrypts the data before it leaves your device.

## Questions and bugs

[Open an issue](https://github.com/9term/9term/issues) and say which version and system you use. Issues are public, so leave out passwords, keys and server addresses.
