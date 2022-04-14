**Exposer** is the term given to IPNS-Link software that contains a **Listener** and a **Publisher**, they are responsible for exposing Origins, advertising Origins by their OriginID, and for communicating necessary information to IPNS-Link Gateways.

## Components

### Listener

The Listener is an IPFS node which listens in for incoming p2p-streams and forwards them to the relevant Origin, the Listener doesn't participate in the DHT and thus can only be connected to directly by it's multiaddresses, the Listener is always active, but, the lack of DHT means it incurs no background bandwidth usage.

#### Listener node config

(See https://github.com/ipns-link/ipns-link/blob/main/ipns-link for reference)

```
-- Variables --
republish_interval = 900 (Default in https://github.com/ipns-link/ipns-link/blob/main/ipns-link)

-- Profile --
'ipfs init -e --profile server'

-- Enable 'ipfs p2p' support --
Experimental.Libp2pStreamMounting true

-- Efficient streaming --
Experimental.FilestoreEnabled true
Reprovider.Strategy pinned
Reprovider.Interval "${republish_interval}s"
Ipns.RepublishPeriod "${republish_interval}s"

-- No DHT --
Routing.Type none

-- NAT Traversal --
Swarm.EnableRelayHop false
Swarm.RelayService.Enabled false
Swarm.DisableNatPortMap false
Swarm.Transports.Network.Relay true
Swarm.EnableAutoRelay true
Swarm.RelayClient.Enabled true
Swarm.EnableHolePunching true
AutoNAT.ServiceMode disabled

-- Connection Manager --
Swarm.ConnMgr.Type basic
Swarm.ConnMgr.GracePeriod 60m0s
Swarm.ConnMgr.LowWater 500
Swarm.ConnMgr.HighWater 550

-- Unix Sockets instead of ports --
Addresses.API "/unix/${IPFS_PATH}/api-socket"
Addresses.Gateway "/unix/${IPFS_PATH}/gateway-socket"
```

### Publisher

The Publisher is an IPFS node which periodically publishes Manifests for all Origins, the Publisher does participate in the DHT, but, it only does so while publishing and sleeps after the task is done, Manifests are inlined into IPNS records and published with IPNS-PubSub under the Origin's keypair.

#### Publisher node config

(See https://github.com/ipns-link/ipns-link/blob/main/ipns-link for reference)

```
-- Profile --
ipfs init -e --profile server

--  Disable AutoRelay. See 'pub_addrs' for added benefit (https://github.com/ipns-link/ipns-link/blob/main/ipns-link#L210) --
Swarm.EnableAutoRelay false
Swarm.RelayClient.Enabled false

-- Peer with content-providers to increase swarm size (See https://docs.ipfs.io/how-to/peering-with-content-providers/#content-provider-list) --
Peering.Peers '[
    {"ID":"QmcfgsJsMtx6qJb74akCw1M24X1zFwgGo11h1cuhwQjtJP"},
    {"ID":"QmWaik1eJcGHq1ybTWe7sezRfqKNcDRNkeBaLnGwQJz1Cj"},
    {"ID":"QmNfpLrQQZr5Ns9FAJKpyzgnDL2GgC6xBug1yUZozKFgu4"},
    {"ID":"QmPo1ygpngghu5it8u4Mr3ym6SEU2Wp2wA66Z91Y1S1g29"},
    {"ID":"QmRjLSisUCHVpFa5ELVvX3qVPfdxajxWJEHs9kN3EcxAW6"},
    {"ID":"QmPySsdmbczdZYBpbi2oq2WMJ8ErbfxtkG8Mo192UHkfGP"},
    {"ID":"QmSarArpxemsPESa6FNkmuu9iSE1QWqPX2R3Aw6f5jq4D5"},
    {"ID":"QmUEMvxS2e7iDrereVYc5SWPauXPyNwxcy9BXZrC1QTcHE"},
    {"ID":"QmNSYxZAiJHeLdkBg38roksAR9So7Y5eojks1yjEcUtZ7i"},
    {"ID":"QmUd6zHcbkbcs7SMxwLs48qZVX3vpcM8errYS7xEczwRMA"},
    {"ID":"QmbVWZQhCGrS7DhgLqWbgvdmKN7JueKCREVanfnVpgyq8x"},
    {"ID":"QmdnXwLrC8p1ueiq2Qya8joNvk3TVVDAut7PrikmZwubtR"},
    {"ID":"12D3KooWCRscMgHgEo3ojm8ovzheydpvTEqsDtq7Vby38cMHrYjt"},
    {"ID":"12D3KooWQtpvNvUYFzAo1cRYkydgk15JrMSHp6B6oujqgYSnvsVm"},
    {"ID":"12D3KooWQcgCwNCTYkyLXXQSZuL5ry1TzpM8PRe9dKddfsk1BxXZ"}
    ]'

-- Disable Swarm Management, 'Peering.Peers' already defines swarm peers (since Publisher mostly sleeps) --
Swarm.ConnMgr.Type none

-- Unix Sockets instead of ports --
Addresses.API "/unix/${IPFS_PATH}/api-socket"
Addresses.Gateway "/unix/${IPFS_PATH}/gateway-socket"
```

## Commands

(See https://github.com/ipns-link/ipns-link/blob/main/MANUAL.md for reference)

`ipns-link version` - Outputs the version number of the current install.

`ipns-link init` - Initializes or resets the ipns-link repository at `$HOME/.ipns-link`. The command will prompt you for your preferred text-editor for when `ipns-link config` is used.

`ipns-link daemon [-n]` - Launches the exposer engine in the background. If `-n` is passed, regenerate the PeerID of the Listener thus invalidating all prior caches within all Gateways.

`ipns-link log` - Real-time monitoring of daemon's activity. The log is stored at `$HOME/.ipns-link/log`.

`ipns-link quit` - Shutdown the daemon.

`ipns-link list` - List all existing keys that are currently stored in the Publisher (does not include any `stream_oid` stored in the Listener).

`ipns-link gen <keyName>` - Generates a libp2p-keypair with the label `<keyName>` and the default config.

`ipns-link del <keyName>` - Deletes the libp2p-keypair labelled `<keyName>`.

`ipns-link rename <old_keyName> <new_keyName>` - Changes the label of libp2p-keypairs from `<old_keyName>` to `<new_keyName>`.

`ipns-link export <keyName> [<output/path>]` - Exports the libp2p-keypair labelled `<keyName>` as a file at `<output/path>`. If `<output/path>` is undefined, output the libp2p-keypair at `./<keyName>.key`.

`ipns-link import <keyName> <input/path>` - Imports the libp2p-keypair from a file at `<input/path>` under the label `<keyName>`.

`ipns-link config <keyName>` - Edits the configuration associated with `<keyName>`. If `<keyName>` is undefined, edit the global configuration.

`ipns-link expose <keyName> [<socket>|<URL>]` - Exposes the Origin at the given `<socket>`, or `<URL>`, at `<keyName>`. `<socket>` denotes an IPv4 TCP socket of the form `<IP>:<port>`. If `<socket>` and `<URL>` are undefined, use the value of `.local.destination` as defined in the config of `<keyName>`. If `.local.destination` is undefined, use `127.0.0.1:80`. If the URL provided is `https://<some.domain>.<tld>`, setup a proxy to handle SSL.

`ipns-link hide <keyName>` - Unexposes the Origin behind `<keyname>`, use `ipns-link expose` to unhide the Origin again.

`ipns-link cache <path/to/file/or/dir>` - Adds the given files or directories to the Listener's cache for access over IPFS.

### Config Options

(See https://github.com/ipns-link/ipns-link/blob/main/MANUAL.md for reference)

#### Global Config

```
version: "Repo version" [Do not edit manually]
editor: "Command or absolute path of text editor"
Listener: "PeerID of Listener node"
Listener.port: "The TCP port the Listener listens on" [If "null" or blank, use a random TCP port]
Publisher: "PeerId of Publisher node"
Publisher.port: "The TCP port the Publisher listens on" [If "null" or blank, use a random TCP port]
```

#### Key-specific Config

(See https://github.com/ipns-link/specs/wiki/Manifest for the Manifest's resulting config)

```
local: "Config options not included in the Manifest"
local.endpoint: "The URL or Unix Socket of the Origin to expose"
on_fail: "The URL, /ipfs/, or /ipns/ address to redirect users to when the Origin is unreachable" [If "null" or blank, don't redirect to anything]
host: "The value of the 'Host:' header the Gateway sets when proxying the Origin"
cache: "The /ipfs/, /ipns/, or static directories the Gateway will cache (See sub-options below)"
cache.CID: "The /ipfs/ or /ipns/ addresses that the Gateways will resolve and cache on Manifest updates"
cache.path: "The path of a directory local to the Listener the Gateway will cache"
stream: "The /ipns/ or static directories that the Gateways will resolve continuously and cache (See sub-options below)"
stream.KEY: "The /ipns/ address the Gateway will cache"
stream.path: "The path of a directory local to the Listener the Gateway will cache"
```