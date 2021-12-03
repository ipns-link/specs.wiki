**Manifests** are HTML files, they are responsible for telling the Gateway about the multiaddresses of the Listener in order for them to establish a connection with the Manifest's owner (an Origin). Here is the template that Manifest's follow:

## Template
```
<meta http-equiv="refresh" content="0; url=https://official-gateway.tld/ipns/Key">

<title>Redirecting...</title>

If you are not redirected automatically, follow this 
<a href='https://official-gateway.tld/ipns/Key'>link</a>

<!--IPNS-Link--
ciphertext in multibase (base64, inline)
https://trusted-gateway1.tld
https://trusted-gateway2.tld
--IPNS-Link-->
```

Within the `<!--IPNS-Link--` section is some ciphertext and a list of domains. The ciphertext is a GPG encrypted JSON encoding of the multiaddresses of the Listener, the `on_fail` option, and any other configs which should only be readable to those able to decrypt the ciphertext. The JSON in the ciphertext is encrypted differently for three use-cases:

1. Trusting all Gateways. The JSON is encrypted with GPG and the password `ipns-link`, this password is public knowledge and so any Gateway can decrypt the ciphertext.
2. Trusting only trusted Gateways. The JSON is encrypted with GPG and the advertised public keys of the trusted Gateways, only the trusted Gateways possess the private keys for these public keys, therefore, only the trusted Gateways can decrypt the ciphertext.
3. Trusting a Private Gateway. The JSON is encrypted using an AES128 symmetric key derived from the PeerID of the Listener, since the Listener doesn't participate with the DHT it's PeerID isn't public knowledge, only a Private Gateway who is told the PeerID of the Listener can decrypt the ciphertext.

Above the `<!--IPNS-Link--` section, the Manifest includes redirects to trusted Gateways. Accessing the Manifest through a standard IPFS gateway will cause a redirect to an IPNS-Link Gateway who can handle the proxying, they are excluded from the Manifest in the case where a Private Gateway is used.

## Manifest JSON Config
The JSON contains config options which the Gateways will use for that specific Origin, here are all the available config options:

```
{
  "cache": {
    "path": null,
    "CID": null
  },
  "on_fail": null,
  "stream": {
    "path": null,
    "keyID": null
  },
  "ipns-e2e-only": bool,
  "host": "hostname",
  "multiaddress": {
    "route": [      "/ip4/147.75.195.153/tcp/4001/p2p/QmW9m57aiBDHAkKj9nmFSEn7ZqrcF1fZS4bipsTCHburei/p2p-circuit",      "/ip4/147.75.195.153/udp/4001/quic/p2p/QmW9m57aiBDHAkKj9nmFSEn7ZqrcF1fZS4bipsTCHburei/p2p-circuit",
      "/ip4/13.235.23.238/tcp/4001"
    ],
    "ID": "12D3KooWN3z1MsVZoTYnVLKzu6rFz7xDaaW8iXuyn7AFXztZRYA3"
  }
}
```
*Values that must be non-null have been assigned imaginary values for illustration.*

`cache` - The Gateway serves GET requests for all paths prefixed with `<cache.path>` from the immutable (static) directory at `/ipfs/<cache.CID>`. All these requests are served from IPFS and not from the Origin, thus reducing latency and offloading from the Origin.

`on_fail` - On failure to connect with the Listener, the Gateway is to 307 redirect the browser to `<on_fail>`. The redirect destination might be a URL, an IPFS path `/ipfs/*` or an IPNS-key `/ipns/*`. If null or empty, the Gateway shall instead issue a 504 error code.

`stream` - The Gateway serves GET requests for all paths prefixed with `<stream.path>` from the mutable (dynamic) directory at `/ipns/<stream.keyID>`. All these requests are served from IPFS and not from the Origin, thus reducing latency and offloading Origin.

`host` - The Gateway will use `<host>` as the Host header while connecting to the Origin.

`ipns-e2e-only` - When true, the Gateway will always redirect `kid.ipns.gateway.tld/*` to `kid.e2e.gateway.tld/*` thus forcing TCP passthrough for that Origin's IPNS resources.

`multiaddress` - Contains the multiaddresses of the Listener.