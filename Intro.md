Welcome, this Wiki covers the full functionality of both Exposers and Gateways, this Wiki will be expanded on over time with feature additions and changes. For now, the Wiki may appear quite empty.

### Participants

This section defines every "node" or individual involved with IPNS-Link.

Origin : The http-server that is to be exposed. Each Origin is assigned a unique Libp2p-keypair. A hash of the corresponding public key becomes the IPNS name that the Origin-server would ultimately be addressed by. Note : By IPNS-name or IPNS-key, henceforth, we shall refer to this hash.

Listener : An IPFS node that listens for incoming connections over p2p-streams and forwards them to the Origin-server(s). The protocol name is /x/ipns-link/IPNS-key

Publisher : An IPFS node whose sole job is to periodically publish a Manifest for each Origin, containing the multiaddresses of the Listener and metadata about the Origin. The Manifest is published using IPNS pubsub under the IPNS-key of the corresponding Origin. Note : The same IPFS node may perform as both Listener and Publisher. However, separating the nodes helps reduce bandwidth consumption.

Gateway (Proxy) : An IPFS-aware http-proxy that, when given an IPNS-Key, connects the web-site visitors / end-users to the corresponding Origin via the Listener, after processing the Manifest published under that key. Note : This is distinct from an IPFS-gateway, which can only serve static content from IPFS. The proxy Gateway can either be hosted locally by the end-user or publicly by a third-party.

Browser : Any user-agent, such as the browser, cURL, HTTPie, Postman etc. that can make http(s) requests to a Gateway on behalf of the end-user.
