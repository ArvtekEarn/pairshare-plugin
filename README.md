# PairShare for JetBrains IDEs

Free live pair programming between JetBrains IDEs: a Code With Me alternative.

![Two editors with shared cursors](media/1-co-editing.png)

- **Real-time co-editing** of any text file in the host's project. Edits never conflict (operational transformation).
- **Coloured cursors and selections** with names.
- **Follow the host:** guests jump to the file the host opens.
- **No account, no cloud, no tracking.** Connect directly (same network, VPN or Tailscale) or through your own relay, a single jar.
- **End-to-end encrypted** (AES-256-GCM). The key exists only in the invite.
- **Secrets stay home:** `.env` files, keys, certificates and credentials are never offered to guests.
- **Up to 8 guests**, free.

Works in IntelliJ IDEA, PyCharm, WebStorm, Rider, GoLand, CLion, PhpStorm, RubyMine, RustRover and Android Studio, version 2025.3 or later.

## Use it
1. Install **PairShare** from *Settings | Plugins | Marketplace*.
2. The host picks *Tools | PairShare | Start Session* and sends the invite.
3. The guest picks *Tools | PairShare | Join Session* and pastes the invite.

## Bugs and requests
Open an [issue](https://github.com/ArvtekEarn/pairshare-plugin/issues).

## Licence
[EULA](EULA.md). The source is not public.
