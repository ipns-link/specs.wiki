**Manifests** are HTML files, they are responsible for telling the Gateway about the multiaddresses of the Listener in order for them to establish a connection with the Manifest's owner (an Origin). Here is the template that Manifest's follow:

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

Within the `<!--IPNS-Link--` section is some ciphertext and a list of domains. The ciphertext is a GPG encrypted, JSON encoded string containing the multiaddresses of the Listener, the `on_fail` string, and any other configs which are only to be read by those able to decrypt the ciphertext. This ciphertext is encrypted for three purposes:

1. Trusting all Gateways. The ciphertext is encrypted with GPG and the password `ipns-link`, this password is public knowledge and so any Gateway can decrypt the ciphertext.
2. Trusting only trusted Gateways. The ciphertext is encrypted with GPG and the advertised public keys of the trusted Gateways, only the trusted Gateways possess the private keys for these public keys, therefore, only the trusted Gateways can decrypt the ciphertext.
3. Trusting a Private Gateway. The ciphertext is encrypted using an AES128 symmetric key derived from the PeerID of the Listener, since the Listener doesn't participate with the DHT it's PeerID isn't public knowledge, only a Private Gateway who is told the PeerID of the Listener can decrypt the ciphertext.

Above the `<!--IPNS-Link--` section are redirects to a trusted Gateway, accessing the Manifest through a standard IPFS gateway will cause a redirect to an IPNS-Link Gateway who can handle the proxying, they are excluded from the Manifest in the case where a Private Gateway is used.