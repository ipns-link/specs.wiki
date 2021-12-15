**IPNS-Link Gateways**, like IPFS Gateways, act as a bridge between IPFS and HTTP. Their purpose is to take the libp2p connection, formed between an internal go-ipfs node and the Listener of an Exposer, and use that connection to serve a website over a path or subdomain.

## Components

### Internal IPFS node

This is an internal go-ipfs or js-ipfs node which is run within every IPNS-Link Gateway, this node is responsible for the following:

- Resolving the IPNS-Key of the Manifest.
- Decrypyting the ciphertext within the Manifest to find the Listener's multiaddresses.
- Establishing a connection to Listener nodes and then peering with them.
- Forwarding the ports given by p2p-proxy over the libp2p connection to the **Webserver**.
- Caching and serving files found under `{cache,stream}_path` on behalf of the Listener.

However, this internal IPFS node is **not** responsible for caching all `/ipfs/*` and `/ipns/*` addresses like a normal IPFS Gateway, the content IPNS-Link Gateways already caches plus the content of the regular IPFS network would dramatically increase the amount of disk space required by Gateway operators otherwise. Instead, the internal IPFS node will offload to Public IPFS Gateways such as https://ipfs.io, https://dweb.link, etc, as governed by the following rules:

#### `kid.ipns.gateway.tld`

- This address is resolved by the internal IPFS node.
- The file we get from resolving this address is checked for a `<!--IPNS-Link--` comment block.
- If the comment block **is** present, the file is saved as `/man-cache/kid.man` in the internal IPFS node. Simultaneously, the ciphertext is decrypted in the Manifest and the JSON is saved to `/json-cache/kid.json` in the **Fileserver** so that `/man-cache/kid.man` doesn't need to be decrypted every time.
- If the comment block is **not** present, and there's no `kid.{man,json}` file of the same key name, then the Gateway will do a 307 redirect to `gateway.tld/ipns/kid` (See further ahead for what happens next).

#### `cid.ipfs.gateway.tld`

- This address will immediately be redirected to `gateway.tld/ipfs/cid` (See further ahead for what happens next).

#### `kid.ipns.gateway.tld/{cache,stream}_path`

- This address is resolved by the Webserver.
- The internal IPFS node will cache all files found under `{cache,stream}_path` and make them available under URLs of the form `kid.ipns.gateway.tld/{ipfs,ipns}/cid`.
- If `kid.ipns.gateway.tld/{ipfs,ipns}/cid` is used, then they are resolved by the internal IPFS node.
- If `gateway.tld/{ipfs,ipns}/cid` is used, then they are resolved by a random Public IPFS Gateway.

#### `gateway.tld/{cache,stream}_path`

- This address is invalid and will return a 404 error.

#### `gateway.tld/{ipfs,ipns}/*`

- This address is resolved by a random Public IPFS Gateway.
- Even if this address is for a valid Manifest, cache, or stream file, they will **always** be redirected to a random Public IPFS Gateway since they don't match their correct formats as defined above.

#### `gateway.tld/*` (Except `gateway.tld/{ipfs,ipns}/*`)

- This address is resolved by the Webserver.
- The Webserver will check in the Fileserver if the requested files or directories are allowed to be exposed. **`/json-cache/*` should never be exposed for anyone to see**.

### Fileserver

This is a simple fileserver which stores the following:

- The internal files of the Gateway served by the Webserver, such as `index.html`, etc.
- The public key of the Gateway available at `gateway.tld/publickey`, which is used for trusting Gateways.
- `kid.json` files stored under `/json-cache/`.

Note that the Fileserver could be a part of the Webserver and does not necessarily have to be a separate application.

### Webserver

This is a simple webserver which does the following:

- It serves the internal files for the main website at `gateway.tld`.
- It serves the Origins, that are made accessible by the ports exposed by the p2p-proxy connection, under the subdomain `kid.ipns.gateway.tld`.
- It serves the response given by Public IPFS Gateways for when `gateway.tld/{ipfs,ipns}/*` is requested under `gateway.tld/{ipfs,ipns}/*`.

## Step-by-step Sequence

TBD

## Failure Conditions

1. If `gateway.tld/{ipfs,ipns}/*` can't be resolved, return a 404 error.
2. If `gateway.tld/{cache,stream}_path` is given, return a 404 error.
3. If `kid.ipns.gateway.tld` can't be resolved, return a 404 error.
4. If `cid.ipfs.gateway.tld` is given, do a 307 redirect to `gateway.tld/ipfs/cid`.
5. If `kid.ipns.gateway.tld` can be resolved, but the file doesn't have a `<!--IPNS-Link--` comment block, do a 307 redirect to `gateway.tld/ipns/kid`.
6. If `kid.ipns.gateway.tld` can be resolved, but the ciphertext can't be decrypted, do a 307 redirect randomly to one of the trusted Gateways listed below the ciphertext. If no trusted gateways are listed, return a 403 error.
7. If `kid.ipns.gateway.tld` can be resolved and the ciphertext can be decrypted, but the multiaddresses for the Listener don't lead anywhere, do a 307 redirect to the URL specified by `on_fail` in the JSON. If `on_fail` is empty or the URL itself returns a 404, return a 504 error.
8. If `kid.ipns.gateway.tld` can be resolved, the ciphertext can be decrypted, the Listener can be contacted, but, the connection has no p2p-proxy ports exposed for the Gateway to use (or the ports don't function), return a 404 error.