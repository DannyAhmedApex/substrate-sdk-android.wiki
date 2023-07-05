
Most digital signature schemes provide the following features:

- **Key generation.** The signature scheme must provide a method for generating a random private key from the set of all possible private keys and a corresponding public key that can be used to verify the authenticity of the private key.
- **Message signing.** The signature scheme must provide a method that produces a signature for a given message and private key.
- **Signature verification.** The signature scheme must provide a method to accept or reject the authenticity of a message based on the message, public key, and signature being evaluated.
Different signature schemes use different algorithms to perform these operations. Regardless of the mathematics used, all signature schemes are designed to achieve two main outcomes:

Authenticity of the signature generated for a given message and private key is verified by using the corresponding public key.
Integrity of the message can be reasonably assumed because generating a valid signature without the private key isn't computationally feasible.
The following signature schemes are supported in Substrate-based chains:

<html>
<body>
<!--StartFragment-->

Scheme | Description
-- | --
ed25519 | The Ed25519 signature scheme is based on the Edwards-curve Digital Signature Algorithm (EdDSA) signature scheme—a variant of Schnorr signatures—that uses SHA-512 and Curve25519. This signature scheme produces more secure signatures and is significantly faster at signing messages than the ECDSA signature scheme.
sr25519 | The Sr25519 signature scheme is the default signature scheme for Substrate. This signature scheme is based on the Schnorrkel variant that uses Schnorr signatures with Ristretto point compression. The Sr25519 signature scheme supports additional features—such as hierarchical deterministic key derivation, multi-signature signing, and a verifiable random function—that are particularly useful in a blockchain environment.
ecdsa | The Elliptic Curve Digital Signature Algorithm (ECDSA) is a variant of the Digital Signature Algorithm (DSA) that uses the Secp256k1 elliptic curve cryptography. This signature scheme was used initially in Bitcoin and Ethereum because of the patent protecting Schnorr signatures. Using the ECDSA signature scheme complicates some advanced cryptographic techniques, such as threshold signatures.

<!--EndFragment-->
</body>
</html>


# Schnorrkel algorithm (sr25519)

Sr25519 is a special way to create and verify digital signatures, which are like electronic signatures that ensure the authenticity and integrity of digital information. It uses a mathematical curve called Ristretto255 to do this.

To use Sr25519, you generate a pair of keys: a private key and a public key. The private key is a secret number, while the public key is derived from the private key. The private key is used to create a signature, and the public key is used to verify the signature.

When you want to sign a message, you combine your private key with the message using a special function called a hash function. The hash function takes the message and produces a fixed-length code called a digest. Then, using some clever math, you create a digital signature using your private key and the digest.

To verify the signature, someone else takes your public key, the signature, and the original message. They perform some mathematical calculations using the public key and the digest to check if the signature is valid. If the calculations are successful, it means the signature is genuine and the message hasn't been tampered with.

One important thing about Sr25519 is that it's designed to be secure even if someone tries to attack it by analyzing things like the time it takes to compute the signature. It achieves this by using a technique called "schnorrkelization" that makes it resistant to such attacks.

Overall, Sr25519 is a cryptographic algorithm that provides a way to create and verify digital signatures, ensuring the security and trustworthiness of digital information in decentralized systems like blockchains.
