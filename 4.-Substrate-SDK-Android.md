Native Android SDK for developing client apps for Substrate-based networks

# Implementation

Implement library in build.gradle file.

`implementation "io.github.nova-wallet:substrate-sdk-android:1.6.3"`

# Generate Mnemonic phrase

It will generate random 12 different words which formate a sentence

`MnemonicCreator.randomMnemonic(Mnemonic.Length.TWELVE)`

e-g Output: nerve gesture jealous wealth rally priority apple visual mom boil evoke six

# Generate Keypairs

```kotlin
 val mnemonicWords = "nerve gesture jealous wealth rally priority apple visual mom boil evoke six"
 val entropy = mnemonicWords?.let(MnemonicCreator::fromWords)?.entropy
 val decodedDerivationPath = decodeDerivationPath(derivationPath, ethereum = false)

 val seeds = SubstrateSeedFactory.deriveSeed32(mnemonicWords, password)
 val junctions = decodedDerivationPath?.junctions.orEmpty()
 val sr25519Keypair = SubstrateKeypairFactory.generate(encryptionType, seed, junctions) 
```
To understand more about how the sr25519 keypairs are generated let's get deep down inside Library methods
  
> Library methods internally calling after calling `SubstrateKeypairFactory.generate(...)` method

```kotlin
fun generate(
    encryptionType: EncryptionType,
    seed: ByteArray,
    junctions: List<Junction> = emptyList()
): Keypair = when (encryptionType) {
    EncryptionType.SR25519 -> Sr25519SubstrateKeypairFactory.generate(seed, junctions)
    EncryptionType.ED25519 -> Ed25519SubstrateKeypairFactory.generate(seed, junctions)
    EncryptionType.ECDSA -> ECDSASubstrateKeypairFactory.generate(seed, junctions)
}
```

```kotlin
internal fun <K : Keypair> KeypairFactory<K>.generate(
    seed: ByteArray,
    junctions: List<Junction>
): K {
    val parentKeypair = deriveFromSeed(seed)

    return junctions.fold(parentKeypair) { currentKeyPair, junction ->
        deriveChild(currentKeyPair, junction)
    }
}
```

```kotlin
fun deriveFromSeed(seed: ByteArray): Sr25519Keypair {
        val keypairBytes = Sr25519.keypairFromSeed(seed)

        return decodeSr25519Keypair(keypairBytes)
    }
```

```kotlin
 fun decodeSr25519Keypair(bytes: ByteArray): Sr25519Keypair {
        val privateKey = bytes.copyOfRange(0, 32)
        val nonce = bytes.copyOfRange(32, 64)
        val publicKey = bytes.copyOfRange(64, bytes.size)
        return Sr25519Keypair(
            privateKey,
            publicKey,
            nonce
        )
    }
```
