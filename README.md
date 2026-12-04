# selfchat mailbox server downloads

Downloads of **selfchat-server**, the mailbox server: it holds your
messages while your devices are off, and only ever stores encrypted data.

**[Download the latest version](https://github.com/selfchat/mailbox-server-releases/releases/latest)**

Each `server-vX.Y.Z` release has:

- static Linux binaries for x86-64 and ARM64 (a Raspberry Pi 3 or newer,
  most NAS boxes and servers), with checksums;
- `install.sh`, the one-command installer, and the systemd service;
- `docker-compose.yml`.

The Docker image is `ghcr.io/selfchat/server`, for x86-64 and ARM64.

The easiest way to set one up is from the app: **Settings → Mailbox → Add
a mailbox server** gives you a command to paste on the server. Each
release's notes are the setup guide, for a Raspberry Pi, a NAS, a rented
server or Docker.

## About this repository

selfchat is open source: the mailbox server's source is in
[selfchat/mailbox-server](https://github.com/selfchat/mailbox-server), and
every download here is built from it by
[the release workflow](.github/workflows/release.yml), so each one comes
from a recorded build of public code.

Found a problem? Open an issue in
[selfchat/mailbox-server](https://github.com/selfchat/mailbox-server/issues).

## selfchat's repositories

| Repository | What's in it |
| --- | --- |
| [client](https://github.com/selfchat/client) | The app, for Windows, macOS and Linux |
| [proto](https://github.com/selfchat/proto) | The protocol, shared by the app and every server |
| [mailbox-server](https://github.com/selfchat/mailbox-server) | The mailbox server, which holds your messages while you're offline, and the push relay |
| [community-server](https://github.com/selfchat/community-server) | The community server |
| [gif-relay](https://github.com/selfchat/gif-relay) | The GIF relay |
| [website](https://github.com/selfchat/website) | The landing page and guides |
| [client-releases](https://github.com/selfchat/client-releases), [mailbox-server-releases](https://github.com/selfchat/mailbox-server-releases), [community-server-releases](https://github.com/selfchat/community-server-releases) | Downloads, built from the source by GitHub Actions (you are here) |
