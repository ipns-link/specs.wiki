**Exposer** is the term given to IPNS-Link software that contains a **Listener** and a **Publisher**, they are responsible for exposing Origins, advertising Origins by their **KID** (Key Identifier), and for communicating with Gateways.

## Components

### Listener

The Listener is an IPFS node which listens in for incoming p2p-streams and forwards them to the relevant Origin, the Listener doesn't participate in the DHT and thus can only be connected to directly by it's multiaddresses, the Listener is always active, but, the lack of DHT means it incurs no background bandwidth usage.

#### Listener node config

(See https://github.com/ipns-link/ipns-link/blob/main/ipns-link for reference)

```
-- Variables --
republish_interval = 900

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


### Service Exposer


## Commands