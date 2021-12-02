The IPNS-Link team has made many decisions on how and why we do certain things in certain ways, this page hopefully explains most of the considerations we have taken.

## Considerations

### Why do Gateways initiate the connection with the Exposers?
Having Gateways be the initiators helps with malicious nodes, you can have malicious Gateways or malicious Exposers which spam the connected peers, however, malicious Gateways are much easier to deal with in IPNS-Link's case.

Exposers can mitigate against attacks by encrypting the Listener's multiaddresses for trusted Gateways to read, this prevents unknown Gateways from being able to find the Listener in order to spam them. Gateways, with the exception of local and private Gateways, don't have this option as they have a domain name to be found by, this would force them to deploy traditional spam protection which isn't as effective.

### Why IPFS instead of just Libp2p?

IPNS-Link relies heavily on many features that IPFS offers. For instance, IPNS provides proof of ownership as only the person with the Origin's keypair can publish the Manifest under the same IPNS address, IPFS provides offloading of static content away from the Origin thus reducing bandwidth usage, etc.

## Issues

### Preventing Gateways from snooping on connections between Origins and Browsers

Currently, Gateways can easily read what's being sent between the Origin and Browser as both the libp2p and HTTPS connections terminate at the Gateway, however, it doesn't have to be this way: https://github.com/ipns-link/specs/discussions/3

Greenhouse (https://greenhouse.server.garden/) uses TLS passthrough to let TLS connections terminate at the Origin instead of the Gateway, TLS connections between the Browser and Origin can only be decrypted be either participant since they are the only ones who know the TLS keys, this would prevent the Gateway from snooping on connections.

However, doing this prevents the Gateway from being able to see IPFS relative URLs coming from the Origin to resolve them. To get around this, the Origin can specify that parts of the website are fetched from `IPNS-Key.tls.gateway.tld` instead of `IPNS-Key.ipns.gateway.tld`, this means IPFS relative URLs can be resolved in `.ipns` while login forms can be passed through `.tls` without risk of snooping.