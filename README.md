# sing-box

[![Build](https://github.com/fkzys/sing-box/actions/workflows/build.yml/badge.svg)](https://github.com/fkzys/sing-box/actions/workflows/build.yml)
![License](https://img.shields.io/github/license/fkzys/sing-box)

[sing-box](https://github.com/SagerNet/sing-box) packaged as an OCI image for linux/amd64, built from a pinned upstream release and published to GHCR.

## Image

The image is published to `ghcr.io/fkzys/` under the name stored in [`OBFS_NAME`](OBFS_NAME).\
Tags are the upstream version from [`VERSION`](VERSION) without the `v` prefix, plus `latest` for the same build:

```bash
IMAGE="ghcr.io/fkzys/$(cat OBFS_NAME)"
VERSION=$(sed 's/^v//' VERSION)

podman pull "$IMAGE:latest"
podman pull "$IMAGE:$VERSION"
```

## Included

The binary includes gVisor for Tun inbounds, WireGuard, NaiveProxy outbound and QUIC (Hysteria, Hysteria2, TUIC, HTTP/3 DNS).\
The image is Alpine with `bash`, `tzdata`, `ca-certificates`, and `nftables`.

There's no uTLS, DHCP, Clash API, ACME, and Tailscale.\
See the [upstream build documentation](https://sing-box.sagernet.org/installation/build-from-source/) for the full tag list.

## Usage

Run it as a rootless Quadlet. Create
`~/.config/containers/systemd/sing-box.container`, replacing `<OBFS_NAME>` with the value from [`OBFS_NAME`](OBFS_NAME):

```ini
[Unit]
Description=sing-box

[Container]
Image=ghcr.io/fkzys/<OBFS_NAME>:latest
ContainerName=sing-box
Exec=-D /var/lib/sing-box -C /etc/sing-box run
PublishPort=127.0.0.1:8443:8443
Volume=%h/.config/sing-box:/etc/sing-box:ro
Volume=%h/.local/share/sing-box:/var/lib/sing-box
Volume=/etc/localtime:/etc/localtime:ro

[Service]
Restart=always

[Install]
WantedBy=default.target
```

The entrypoint is the sing-box binary, so `Exec` passes flags and subcommands straight through.\
`-C` loads every `*.json` file in the config directory andmerges them while `-D` sets the working directory for the cache and relative paths.\
`PublishPort` should match the port your config listens on. You should also use reverse proxy, e.g traefik.

Put the config in `~/.config/sing-box/`, then load the unit:

```bash
mkdir -p ~/.config/sing-box ~/.local/share/sing-box
systemctl --user daemon-reload
systemctl --user start sing-box.service
loginctl enable-linger "$USER"
```

After editing the config, `systemctl --user restart sing-box.service`.

## License

sing-box from nekohasekai is under GPL version 3 or later, see <https://www.gnu.org/licenses/>\
Everything else is under AGPL-3.0-or-later
