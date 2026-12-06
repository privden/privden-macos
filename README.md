# privden for macOS

**Your den. Your rules.**

A Mac app that turns your Mac into a private chat server, compatible with
[Matrix](https://matrix.org/). Your conversations and files stay on your computer.

*[Читать по-русски](README.ru.md)*

> **This repository holds releases, not source code.** privden is proprietary software; the
> download below is the product. See [Source code](#source-code) for what is open and what is not.

---

## Download

**[privden for macOS — the latest release →](https://github.com/privden/privden-macos/releases/latest)**

`privden-<version>-aarch64.pkg` — for a Mac with Apple silicon (M1 or later). It comes with a
`.pkg.sha256` checksum file.

Not sure which Mac you have? Apple menu → **About This Mac**: a **Chip** line means Apple silicon,
a **Processor** line means Intel. privden for Macs with an Intel processor is not published. If you
have one and need privden on it, write to [support@privden.com](mailto:support@privden.com).

Plans and prices: **[privden.com/pricing](https://privden.com/pricing/)**.
How to use it: **[the documentation](https://wiki.privden.net/)**.

**privden is in public beta, and paid subscriptions are not open yet.** To try a subscription
before the launch, write to [support@privden.com](mailto:support@privden.com) for a free coupon code.

There is also a Windows edition and a Linux edition:
**[privden for Windows](https://github.com/privden/privden-windows)** ·
**[privden for Linux](https://github.com/privden/privden-linux)**.

### Requirements

| | |
|---|---|
| **Mac** | Apple silicon (M1 or later) |
| **System** | macOS 12 Monterey or later |
| **Rights** | An administrator account, to install |
| **Disk** | About 120 MB for the program, plus your messages and files |
| **First run** | An internet connection and an email address, once, to reserve your server's name |

**A work computer may not let privden work.** Macs managed by an employer — with company
security software, a company VPN or device management — often stop other devices from reaching a
server on them, and quietly. If your Mac belongs to your employer, use a personal one.

### Signed by Privden, OsOO, and checked by Apple

The package and every program in it are signed with the Apple Developer ID of **Privden, OsOO**,
and Apple checked the package before it was published (notarization). macOS opens it without a
warning about an unidentified developer.

### Check your download

In Terminal, in the folder you downloaded to, replacing the example name with your file:

```bash
PACKAGE="privden-<version>-aarch64.pkg"
shasum -a 256 -c "$PACKAGE.sha256"
pkgutil --check-signature "$PACKAGE"
```

The first command must say `OK`. The second must name
`Developer ID Installer: Privden, OsOO (425M5WU3G7)` and a trusted timestamp. If either differs,
do not open the package.

### Install

Open the package and follow the installer; it asks for an administrator password. Then open
**privden** from Applications: its icon appears in the menu bar, and the first run reserves your
server's name and creates your account.

To update, open the newer package for the same Mac. It installs over the running privden and keeps
your messages, accounts and settings.

---

## What privden does

You install privden on a Mac at home or in the office. That Mac becomes a private chat server for
the people you invite. They chat with ordinary Matrix apps — Element X, FluffyChat, Element and
others — and the conversations and files stay on your Mac rather than on somebody else's service.
Messages are end-to-end encrypted by default.

The server runs as a system service, so it comes back by itself after a restart, before anyone logs
in. privden is meant for a Mac that stays plugged in: while the server runs, it keeps such a Mac
from falling asleep, and on battery it does not. The privden menu in the menu bar adds people, makes
and restores backups, and moves privden to another computer.

privden speaks English, French, Spanish, Russian and Hungarian.

### Where things go

| What | Where |
|---|---|
| The program | `/Applications/privden.app` |
| Your messages, accounts, settings and logs | `/Library/Application Support/privden` |
| The server's system service | `chat.privden.server`, running as the `_privden` account |

**Uninstall privden…** in the privden menu removes the program and its service, and asks before it
touches your data.

---

## Source code

**The source is private and stays that way.** No fork, no pull requests. What that does and does not
mean:

- **What is closed:** the installer package, the privden app, the setup, the translations. Product
  work, with no bearing on whether your messages are secret.
- **What is open, and is not ours:** the [Matrix protocol](https://spec.matrix.org/), its end-to-end
  encryption, and the [Tuwunel](https://github.com/matrix-construct/tuwunel) server that privden
  runs (Apache-2.0). Anyone who wants to audit the cryptography audits it there, where it is public.
- **Where closed source costs you something:** the privden app creates your accounts and handles your
  password, so it is trusted with *credentials*, though not with message encryption. "Read the
  code" is not an answer we can offer; the signature, Apple's check and the published SHA-256 are.

---

## Bugs and questions

[Issues](https://github.com/privden/privden-macos/issues) are open, for bug reports and questions
about using privden on a Mac. A useful report says your macOS version, the privden version (in
**Settings**), what you did, and what happened. Logs are
in `/Library/Application Support/privden/logs`; **Create a report for support…** in the privden
menu gathers them into a folder. Do not post passwords, keys or private messages.

Feature requests are read but not promised. Because the source is closed, issues about the code
itself cannot be acted on publicly.

---

## Licence

privden is proprietary software, covered by the End User Licence Agreement in [LICENSE](LICENSE).
The package installs it inside the app, as `privden.app/Contents/Resources/LICENSE`, with `NOTICE`
and `THIRD-PARTY-NOTICES.md` beside it.

The third-party components inside it are **not** covered by that agreement and keep their own
licences:

| Component | Licence | Attribution |
|---|---|---|
| Tuwunel server (`tuwunel`, inside `privden.app`) | Apache-2.0 | [NOTICE](NOTICE) |
| Bundled data files (EFF wordlist, password blocklist) | CC BY 3.0 US / MIT | [NOTICE](NOTICE) |
| Rust libraries built into the programs | mixed | `THIRD-PARTY-NOTICES.md`, attached to each release |

`THIRD-PARTY-NOTICES.md` is generated for each build and attached to the release it belongs to, so
it always describes the build you downloaded. It is also installed with the program.

---

## Links

- [privden.com](https://privden.com) — what privden is
- [Plans and prices](https://privden.com/pricing/)
- [Documentation](https://wiki.privden.net/)
- [CHANGELOG.md](CHANGELOG.md) — the macOS release history
- [Matrix](https://matrix.org/) — the open protocol privden speaks
- [Tuwunel](https://github.com/matrix-construct/tuwunel) — the server privden runs
