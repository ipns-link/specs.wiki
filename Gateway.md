**IPNS-Link Gateways**, like IPFS Gateways, act as a bridge between IPFS and HTTP. Their purpose is to take the libp2p connection, formed between an internal go-ipfs node and the Listener of an Exposer, and use that connection to serve a website over a path or subdomain.

## Components

### Internal IPFS node

This is an internal go-ipfs or js-ipfs node which is run within every IPNS-Link Gateway, this node is responsible for the following:

- Resolving the IPNS-Key of the Manifest.
- Decrypyting the ciphertext within the Manifest to find the Listener's multiaddresses.
- Establishing a connection to Listener nodes and then peering with them.
- Forwarding the ports given by p2p-proxy over the libp2p connection to the **Webserver**.

However, this internal IPFS node is **not** responsible for caching all `/ipfs/*` and `/ipns/*` addresses like a normal IPFS Gateway, the content IPNS-Link Gateways already caches plus the content of the regular IPFS network would dramatically increase the amount of disk space required by Gateway operators otherwise. Instead, the internal IPFS node will offload to Public IPFS Gateways such as https://ipfs.io, https://dweb.link, etc, as governed by the following rules:

- If an `/ipns/*` address resolves to a file containing the `<!--IPNS-Link--` comment block then that file is a Manifest, Manifest files are cached and served by the internal IPFS node.
- If an `/ipfs/*` or `/ipns/*` address is given, but, it originates from the Listener node (meaning IPFS Gateways can't find them) then those files are from `cache` or `stream`, those files are cached and served by the internal IPFS node.
- If an `/ipfs/*` or `/ipns/*` address is given, and none of the above is true, then redirect the requests to a random Public IPFS Gateway and pass the results to the Webserver.

### Fileserver

This is a simple fileserver which stores the Gateway's own internal files (e.g. `index.html`) to be served at `gateway.tld` by the Webserver, the Fileserver is also responsible for storing the publically advertised public keys used by Exposers to trust specific Gateways.

### Webserver

This is a simple webserver which does the following:

- It serves the main website at `gateway.tld` using the files in the Fileserver, the Webserver and the Fileserver can be thought of as two parts of the same thing.
- It serves the Origins accessible by the ports exposed by the p2p-proxy connection at `kid.ipns.gateway.tld` or `gateway.tld/ipns/kid` (subdomain always preferred).
- It serves the results given by Public IPFS Gateways for when a normal `/ipfs/*` or `/ipns/*` address is requested at `cid.{ipfs,ipns}.gateway.tld` or `gateway.tld/{ipfs,ipns}/cid`.

## Step-by-step Sequence

TBD

## Failure Conditions

1. If an `/ipfs/*` or `/ipns/*` address can't be resolved, including the IPNS-Key of the Manifest, return a 404 error.
2. If the ciphertext of the Manifest cannot be decrypted, do a 307 redirect randomly to one of the trusted Gateway's URLs specified under the ciphertext.
3. If the ciphertext of the Manifest can be decrypted, but the Listener can't be contacted using the multiaddresses given by the ciphertext, do a 307 redirect to the URL specified by `on_fail` within the ciphertext.