# Brigata Studio-to-Go — Unraid Community Applications template

Unraid CA template for **[Brigata Studio-to-Go](https://github.com/0xC/brigata-studio2go)** — a private, self-hosted AI Studio + agent that runs entirely on your Unraid box. No cloud dependency and no inbound connection required; you reach it on your LAN.

- **Image:** `ghcr.io/0xc/brigata-studio2go:latest` (built + published from the app repo)
- **Template:** [`brigata-studio2go.xml`](brigata-studio2go.xml)
- **App source + full docs:** https://github.com/0xC/brigata-studio2go

## Install (without the store)
On the Unraid terminal:
```sh
wget -O /boot/config/plugins/dockerMan/templates-user/my-brigata-studio2go.xml \
  https://raw.githubusercontent.com/0xC/brigata-studio2go-unraid/main/brigata-studio2go.xml
```
Then **Docker → Add Container →** pick **brigata-studio2go** from the Template dropdown, set the admin password + Anthropic API key + data path, and Apply. Open `http://<tower>:3030`.

## Licensing
These packaging files (template, metadata, docs) are **MIT-licensed** (see `LICENSE`). The Brigata Studio-to-Go **container image is licensed separately** under the Business Source License 1.1, per its own repository.
