# ipfs for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ipfs 0.43.2-1,
packaged unmodified from the official upstream Docker image.
Official site: https://ipfs.tech/
Help / documentation: https://github.com/ipfs/kubo
Source repository: https://github.com/fe2131-art/tos-ipfs
Publisher: fe2131-art

## Package contents

The submitted package (`ipfs-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ipfs-fe2131art.lang`, `ipfs-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-ipfs#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT AND Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-ipfs (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no version or update check. IPFS networking is its core function: the daemon connects to bootstrap peers, DHT nodes and other peers via swarm, Bitswap and libp2p to fetch and serve content, and resolves IPNS names and DNSLink records via DNS. AutoConf is on by default and fetches network configuration from https://conf.ipfs-mainnet.org/autoconf.json every 24h. Opening the WebUI fetches its interface files from the IPFS network (Bitswap) on first use; they are then cached locally. AutoTLS does not fire because the swarm ports are not published, so the node is not publicly reachable. It runs as a non-root user (1000:1000) with the stock entrypoint. No password by default: the RPC API allows full control of the node, so use it only on a trusted LAN and never expose it to the internet. Pinned content is retrievable through the read-only gateway by design. This package is not affiliated with or endorsed by the IPFS project.

## Licence

Upstream licence: MIT AND Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no version or update check. IPFS networking is its core function: the daemon connects to bootstrap peers, DHT nodes and other peers via swarm, Bitswap and libp2p to fetch and serve content, and resolves IPNS names and DNSLink records via DNS. AutoConf is on by default and fetches network configuration from https://conf.ipfs-mainnet.org/autoconf.json every 24h. Opening the WebUI fetches its interface files from the IPFS network (Bitswap) on first use; they are then cached locally. AutoTLS does not fire because the swarm ports are not published, so the node is not publicly reachable. It runs as a non-root user (1000:1000) with the stock entrypoint. No password by default: the RPC API allows full control of the node, so use it only on a trusted LAN and never expose it to the internet. Pinned content is retrievable through the read-only gateway by design. This package is not affiliated with or endorsed by the IPFS project.
