The IPNS-Link team has made many decisions on how and why we do certain things in certain ways, this page hopefully explains most of the considerations we have taken.

### Why do Gateways initiate the connection with the Exposers?
Having Gateways be the initiators helps with malicious nodes, you can have malicious Gateways or malicious Exposers which spam the connected peers, however, malicious Gateways are much easier to deal with in IPNS-Link's case.

Exposers can mitigate against attacks by encrypting the Listener's multiaddresses for trusted Gateways to read, this prevents unknown Gateways from being able to find the Listener in order to spam them. Gateways, with the exception of local and private Gateways, don't have this option as they have a domain name to be found by, this would force them to deploy traditional spam protection which isn't as effective.

### Why IPFS instead of just Libp2p?

IPNS-Link relies heavily on many IPFS-specific features such as **Content Identifiers** (CIDs), IPFS and IPNS act as the foundation on which Manifest publication is done as well as the means of offloading static content away from the Origin, implementing these features ourselves would be a duplication of effort as IPFS already provides both.