**Manifests** are HTML files, they are responsible for telling the Gateway about the multiaddresses of the Listener in order for them to establish a connection with the Manifest's owner (an Origin). Here is the template that Manifest's follow:

```
<meta http-equiv="refresh" content="0; url=https://gateway.tld/ipns/Key">

<title>Redirecting...</title>

If you are not redirected automatically, follow this 
<a href='https://official-gateway.tld/ipns/Key'>link</a>

<!--IPNS-Link--
ciphertext in multibase (base64, inline)
https://trusted-gateway1.tld
https://trusted-gateway2.tld
--IPNS-Link-->
```

Within the `<!--IPNS-Link--` section, you will find some ciphertext and a list of domains. The ciphertext is a GPG encrypted, JSON encoded string containing the multiaddresses of the Listener, the `on_fail` string, and any other information which is only to be read by a set of trusted gateways as defined by the list below it. This ciphertext can be encrypted for three purposes:

1. Trusting all Gateways. This encrypts the ciphertext with GPG using the password `ipns-link`, this password is public knowledge and so any Gateway can decrypt the ciphertext.
2. Trusting only trusted Gateways. This encrypts the ciphertext with GPG using the public keys of the Gateways, only the trusted Gateways possess the private keys for these public keys, therefore, only the trusted Gateways can decrypt the ciphertext.
3. Trusting a Private Gateway. This encrypts the ciphertext using an AES128 symmetric key derived from the PeerID of the Listener, since the Listener doesn't participate with the DHT it's PeerID isn't public knowledge, only a Private Gateway who is told the PeerID of the Listener can decrypt the ciphertext.