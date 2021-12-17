**Exposer** is the term given to IPNS-Link software that contains a **Listener** and a **Publisher**, they are responsible for exposing Origins, advertising Origins by their **KID** (Key Identifier), and for communicating with Gateways.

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

The Publisher is an IPFS node which periodically publishes Manifests for all Origins, the Publisher does participate in the DHT, but, it only does so while publishing and sleeps after the task is done, Manifests are published inline using IPNS-PubSub under it's Origin's KID.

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

### Service Exposer


## Commands