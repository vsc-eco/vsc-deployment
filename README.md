# VSC Node deployment

This repository hosts the Docker Compose file necessary for deploying the VSC node.

Protocol documentation lives at [docs.magiprotocol.com](https://docs.magiprotocol.com); for anything not covered here, ask in [discord](http://discord.gg/yvGXZsQTU6).

### What gets deployed

`docker compose up -d` starts four containers:

| Service        | What it does                                               | Published on                                        |
| -------------- | ---------------------------------------------------------- | --------------------------------------------------- |
| `go-vsc-node`  | the node itself                                            | `10720` TCP + UDP (libp2p, public), `127.0.0.1:8080` (GraphQL) |
| `mongo`        | node state database                                        | `127.0.0.1:27021`                                   |
| `btcd`         | pruned Bitcoin Core instance the node reads the BTC chain from | nothing — reachable only inside the compose network |
| `watchtower`   | pulls new images for the labelled containers once an hour  | nothing                                             |

### Requirements

- [Docker](https://docs.docker.com/get-docker/) and [Docker compose v2](https://docs.docker.com/compose/install/).
- A Linux host with a static public IP, 8 GB RAM and an SSD. The node container is capped at 2 GB, MongoDB at 1 GB, and bitcoind is started with a 2 GB dbcache.
- Around 50 GB of free disk to start with: the node's MongoDB and badger stores are a handful of GB and grow with the chain, and the pruned bitcoind keeps roughly 15–20 GB (it stores the UTXO set, not the whole BTC chain).
- Inbound `10720` TCP **and** UDP open in your firewall. Other validators must be able to reach you; ports 8080 and 27021 are deliberately bound to localhost and must stay that way.
- A Hive account and its **active** key — see [Use a dedicated witness account](#use-a-dedicated-witness-account) before you pick one.

### Setup

1. Install [Docker](https://docs.docker.com/get-docker/) and [Docker compose v2](https://docs.docker.com/compose/install/).

2. `git clone https://github.com/vsc-eco/vsc-deployment`
   Clone this repository as a normal user (not root/admin) to a desired location. It's crucial to ensure the Docker user has write permissions in the directory where you plan to initiate the Docker Compose file.

3. `docker compose run init`
   Initialize the configuration files. This writes `./data/config/`.

4. Edit the config file located at `./data/config/identityConfig.json` and be sure to add in your Hive username and active key:

   ```json
   {
     "HiveUsername": "yourname.magi",
     "HiveActiveKey": "5K..."
   }
   ```

   Only these two values need changing: leave the generated `BlsPrivKeySeed` and `Libp2pPrivKey` in the file untouched. Use the account name without a leading `@`, and use the **active** key — not the posting or owner key. Please run the node on a dedicated account rather than your main Hive account, as described [below](#use-a-dedicated-witness-account).

5. Edit `./data/config/p2pConfig.json`. If you intend to run a witness, change these two keys in the generated file:

   ```json
   {
     "ServerMode": true,
     "AnnounceAddrs": [
       "/ip4/YOUR.PUBLIC.IP.HERE/tcp/10720",
       "/ip4/YOUR.PUBLIC.IP.HERE/udp/10720/quic-v1"
     ]
   }
   ```

   Both default to off/empty, which is fine for a node that only follows the chain but leaves a witness unreachable — see [Configuration](#configuration) and [Troubleshooting](#troubleshooting).

6. `docker compose up -d`
   Start the Docker containers.

### Use a dedicated witness account

Please do **not** run your node on your main Hive account. Create a separate account for the node and name it after your main account by adding the `.magi` suffix:

```
main Hive account:  tibfox
witness account:    tibfox.magi
```

Two reasons:

- **Operators stay recognisable and reachable.** The name says who runs the witness, so anyone can tell at a glance which node belongs to which community member, and we can contact you directly when your node needs attention — a pending upgrade, a stalled node, a misconfiguration — instead of working out who to ask.
- **Smaller blast radius.** The node keeps an active key on disk. On a dedicated account, your main account — with your stake, funds and reputation — is not exposed if that server is ever compromised.

The `.magi` account is created from your main account, which is what makes the link between the two obvious to everyone.

If your node already runs on your main account you don't have to move it right away, but please follow this convention for any new node.

### Starting Up

To launch the node, execute `docker compose up -d` from the command line (or `docker-compose up -d` depending on your docker compose version).

For real-time log observation, use `docker logs go-vsc-node -f`.

To stop the node, run `docker compose down`; your state and keys under `./data` are kept.

### Configuration

All config files live in `./data/config` and are read at startup, so restart the node (`docker compose restart go-vsc-node`) after editing one.

| File                  | Keys worth knowing                                                                                                                                                                                         |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `identityConfig.json` | `HiveUsername`, `HiveActiveKey`, plus the generated `BlsPrivKeySeed` and `Libp2pPrivKey`. **Secret** — see [Backups](#backups).                                                                              |
| `p2pConfig.json`      | `ServerMode` (must be `true` for a witness), `AnnounceAddrs` (your public IP), `Port` (default `10720`; keep it in sync with the published port in `docker-compose.yml`), `BlockedPeers` / `BlockedSubnets` deny lists. |
| `hiveConfig.json`     | `HiveURIs`, the Hive API endpoints the node streams from. Put a fast, reliable one first, or your own Hive node.                                                                                             |
| `dbConfig.json`       | `DbURI` / `DbName` for MongoDB. The compose file already points this at the bundled `mongo` container.                                                                                                       |
| `gqlConfig.json`      | `HostAddr` for the GraphQL server inside the container. The compose file publishes it on `127.0.0.1:8080` only; front it with an authenticated reverse proxy if you need it from outside.                     |

### Backups

`data/config/identityConfig.json` holds your Hive active key, the node's BLS consensus seed and its libp2p identity. Keep an offline copy, keep the file readable only by the Docker user, and never commit or share it. `data/tss-keys/` holds this node's share of the bridge threshold keys and is just as sensitive.

Everything else under `data/` (`vsc-db`, `badger`, `badger-provider`, `.btc-data`) is state the node can rebuild by resyncing.

### Maintenance

The node is designed to self-update as necessary. However, on rare occasions, the deployment configuration may require manual updates not covered by automatic updates. Should such a situation arise, we will inform the community through our usual communication channels [discord](http://discord.gg/yvGXZsQTU6) and [twitter](https://twitter.com/vsc_eco).

You can disable automatic updates by setting the environment variable `AUTO_UPDATE` to _false_. However, we recommend to keep this feature enabled to ensure the node is always up-to-date. In our rapidly evolving ecosystem, it's crucial to keep the node updated for optimal network health.

If you do turn automatic updates off, pin `image:` in `docker-compose.yml` to a digest (`ghcr.io/vsc-eco/go-vsc-node@sha256:...`) and update deliberately with `git pull && docker compose pull && docker compose up -d`.

To roll back an update, pin `image:` to the previous digest listed at <https://github.com/vsc-eco/go-vsc-node/pkgs/container/go-vsc-node/versions> and run `docker compose up -d`. Old images are not kept on the host: `:main` is rebuilt on every merge, so keeping them would fill the disk.

#### Image moved to GitHub Container Registry

The node image is now published as `ghcr.io/vsc-eco/go-vsc-node:main`, built by GitHub Actions in [vsc-eco/go-vsc-node](https://github.com/vsc-eco/go-vsc-node). The old `vscnetwork/go-vsc-node` image on Docker Hub is no longer updated, and automatic updates cannot switch you over by themselves. If your node was set up before this change, run once:

```sh
git pull
docker compose up -d
```

Then check that `docker ps` shows the `ghcr.io/vsc-eco/go-vsc-node:main` image.

Testnet nodes run the `develop` image instead: in `docker-compose.yml`, comment out the `:main` image line and uncomment the `:develop` one (in both the `init` and `go-vsc-node` services).

### Troubleshooting

**The node follows the chain but never produces or signs anything.** Check that `ServerMode` is `true` in `data/config/p2pConfig.json` and restart. With it off, the node can find peers but never advertises itself as dialable, so other validators cannot reach it for block gossip and signing. A participating node logs `module=bp` lines (`GenerateBlock`, `epoch`, `elect`); a node that only logs `module=streamer fetching block range` is not taking part. `ServerMode` is necessary but not sufficient: the account also has to be a registered, staked and elected witness.

**Your own blocks never finalise, although you sign everyone else's.** Symptom: `[WARN] not enough signatures module=bp` with only your own weight. Your node can dial out, but nobody can dial in. Compare `AnnounceAddrs` in `p2pConfig.json` with your actual public IP (`curl -4 ifconfig.me`) and confirm `10720` TCP and UDP are open. Any server move or IP change needs this edit plus a restart.

**`warning no blocks fetched`, or an occasional `error fetching block batch: context deadline exceeded`.** Harmless: the node is polling at the Hive chain tip, or a public Hive API timed out and the same range is retried. If one endpoint is consistently slow or dead, reorder `HiveURIs` in `data/config/hiveConfig.json`.

**The GraphQL endpoint is not reachable from another machine.** That is intended — it is bound to `127.0.0.1:8080`. Put an authenticated reverse proxy in front of it rather than publishing the port.
