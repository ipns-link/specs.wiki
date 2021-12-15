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
- If the IPNS record we retrieve does **not** have an inline file, then we immediately treat it as `key.ipns.gateway.tld` instead and resolve it by a random Public IPFS Gateway.
- If the IPNS record we retrieve **does** have an inline file, we continue to the next check.
- The file we get from resolving this address is checked for a `<!--IPNS-Link--` comment block.
- If the comment block **is** present, the file is saved as `/man-cache/kid.man` in the internal IPFS node. Simultaneously, the ciphertext is decrypted in the Manifest and the JSON is saved to `/json-cache/kid.json` in the **Fileserver** so that `/man-cache/kid.man` doesn't need to be decrypted every time.
- If the comment block is **not** present, and there's no `kid.{man,json}` file of the same key name, then it's treated as `key.ipns.gateway.tld` and is resolved by a random Public IPFS Gateway.

#### `cid.ipfs.gateway.tld`

- This address is resolved by a random Public IPFS Gateway.
- The only difference between `gateway.tld/ipfs/cid` and this URL format is that `cid.ipfs.gateway.tld` has subdomain isolation.

#### `kid.ipns.gateway.tld/{cache,stream}_path`

- This address is resolved by the Webserver.
- The internal IPFS node will cache all files found under `{cache,stream}_path` and make them available under URLs of the form `kid.ipns.gateway.tld/{ipfs,ipns}/*`.
- If `kid.ipns.gateway.tld/{ipfs,ipns}/*` is used, then they are resolved by the internal IPFS node.
- If `gateway.tld/{ipfs,ipns}/*` or `*.{ipfs,ipns}.gateway.tld` is used, then they are resolved by a random Public IPFS Gateway.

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
- It serves the response given by Public IPFS Gateways for when `gateway.tld/{ipfs,ipns}/*` or `*.{ipfs,ipns}.gateway.tld` is requested.

## Step-by-step Sequence

TBD

## Failure Conditions

1. If `gateway.tld/{ipfs,ipns}/*` can't be resolved, return a 404 error.
2. If `gateway.tld/{cache,stream}_path` is given, return a 404 error.
3. If `kid.ipns.gateway.tld`, `key.ipns.gateway.tld`, or `cid.ipfs.gateway.tld` can't be resolved, return a 404 error.
4. If `kid.ipns.gateway.tld` can be resolved, but the ciphertext can't be decrypted, do a 307 redirect randomly to one of the trusted Gateways listed below the ciphertext. If no trusted gateways are listed, return a 403 error.
5. If `kid.ipns.gateway.tld` can be resolved and the ciphertext can be decrypted, but the multiaddresses for the Listener don't lead anywhere, do a 307 redirect to the URL specified by `on_fail` in the JSON. If `on_fail` is empty or the URL itself returns a 404, return a 504 error.
6. If `kid.ipns.gateway.tld` can be resolved, the ciphertext can be decrypted, the Listener can be contacted, but, the connection has no p2p-proxy ports exposed for the Gateway to use (or the ports don't function), return a 403 error.