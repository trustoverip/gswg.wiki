## Definition
Trust based on reliance on [cryptography](https://en.wikipedia.org/wiki/Cryptography) for assurance about the relationship between public and private keys in a [public key infrastructure](https://en.wikipedia.org/wiki/Public_key_infrastructure) (PKI). 

## Examples
* Verification of a [verifiable credential] (VC) is based on cryptographic trust. The VC is digitally signed using the [private key](https://en.wikipedia.org/wiki/Public-key_cryptography) of the issuer. The the signature can then be verified using the issuer's [public key](https://en.wikipedia.org/wiki/Public-key_cryptography), typically by looking up the issuer's [DID] to retrieve the associated [DID document] from a [verifiable data registry].

## See Also
* [inherent trust](inherent-trust)
* [acquired trust](acquired-trust)
* [referential trust](referential-trust)
* [cryptographic trust](cryptographic-trust)

## Notes
* Cryptographic trust is fundamental to the architecture of the [ToIP stack]. See [Design Principles for the ToIP Stack].
* This term is included in the [ToIP Trust Assurance Companion Guide](https://trustoverip.org/wp-content/uploads/2021/10/ToIP-Trust-Assurance-Companion-Guide-ToIP-Approved-V1.pdf).

## Tags

* **#assurance**
