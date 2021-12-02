Welcome, this Wiki covers the full functionality of both Exposers and Gateways, this Wiki will be expanded on over time with feature additions and changes. For now, the Wiki may appear quite empty.

### Participants

This section defines every node and individual involved in the IPNS-Link network.

#### Origin
An **Origin** refers to a HTTP server that is being exposed by IPNS-Link, each Origin is given it's own Libp2p-keypair of which the hash of the public key is the IPNS address pointing to that Origin's **Manifest**, the IPNS address pointing to the Manifest will be referred to as the **IPNS-Key** and similar names.

#### Listener
The **Listener** is an IPFS node which listens in for incoming p2p-streams and forwards them to the relevant Origin, the Listener doesn't participate in the DHT and thus can only be connected to directly by it's multiaddresses, the Listener is always active, but, the lack of DHT means it incurs no background bandwidth usage.

#### Publisher
An IPFS node whose sole job is to periodically publish a Manifest for each Origin, containing the multiaddresses of the Listener and metadata about the Origin. The Manifest is published using IPNS pubsub under the IPNS-key of the corresponding Origin. Note : The same IPFS node may perform as both Listener and Publisher. However, separating the nodes helps reduce bandwidth consumption.

#### Gateway (Proxy)
An IPFS-aware http-proxy that, when given an IPNS-Key, connects the web-site visitors / end-users to the corresponding Origin via the Listener, after processing the Manifest published under that key. Note : This is distinct from an IPFS-gateway, which can only serve static content from IPFS. The proxy Gateway can either be hosted locally by the end-user or publicly by a third-party.

#### Browser
Any user-agent, such as the browser, cURL, HTTPie, Postman etc. that can make http(s) requests to a Gateway on behalf of the end-user.
