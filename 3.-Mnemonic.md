Every time one setup a crypto wallet, he/she is provided 12 (in some case 24) mnemonic phrases and asked to keep it secure. These mnemonics are further used to recover accounts and related crypto balance.

![image](https://github.com/DannyAhmedApex/substrate-sdk-android/assets/108344795/c655a2e7-c443-4acf-8e94-a692d56c3477)

One set of mnemonic can be used to create multiple addresses. This method of generating account was introduced in [BIP32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) & [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) long time ago. Here, we will talk about the BIP39 mnemonic generation process with a simple example.


# BIP39
This BIP describes the implementation of a mnemonic code or mnemonic sentence — a group of easy to remember words — for the generation of deterministic wallets.

It consists of two parts: generating the mnemonic, and converting it into a binary seed. This seed can be later used to generate deterministic wallets using BIP-0032 or similar methods. Lets understand first part of it.


# Mnemonic Generation
Mnemonic generation is a multi-step process. We will go step by step with an example:

## 1. Generate Entropy: 
It starts with entropy generation. With more entropy security is improved but the sentence length increases. It is allowed to be 128–256 bits to generate 12–24 phrases. We will take example of 128 bits which will generated 12 phrases. In our example, below is the entropy generated , in hex & binary:

In hex: 063679ca1b28b5cfda9c186b367e271e

Complete 128 bits are as:

![image](https://github.com/DannyAhmedApex/substrate-sdk-android/assets/108344795/3f74da48-b20c-4caf-aeef-ef6aa27d21ce)

## 2. Generate Checksum:
Second step is about generating checksum.

![image](https://github.com/DannyAhmedApex/substrate-sdk-android/assets/108344795/0e0bf66b-e8d7-40f5-80e4-569a03c02175)

In our case, it is 128/32 = 4 bits. Lets assume, it is 0110 (6 in decimal) in our case. Append this checksum in the end of initial entropy. So, after concatenation, it will be:

![image](https://github.com/DannyAhmedApex/substrate-sdk-android/assets/108344795/56012aec-4081-4194-99b2-120c18427dc1)

## 3. Split: 
Now we need to split it into groups of 11 bits. Right now total bits are 128 + 4 = 132

After split, it will look like:

![image](https://github.com/DannyAhmedApex/substrate-sdk-android/assets/108344795/98e6dbec-ef5f-4c55-8198-bf7c71012ebb)

## 4. Convert to decimal:
 Now we need to convert these bits into its decimal representation as:

![image](https://github.com/DannyAhmedApex/substrate-sdk-android/assets/108344795/8c9424b2-182a-4dc2-aef8-e430440a357f)

These decimal representation varies from 0–2047. These work as an index to mnemonic word list. This word list can be found [here](https://github.com/bitcoin/bips/blob/master/bip-0039/bip-0039-wordlists.md).

## 5. Find out Words: 
Now words will be chosen from the wordlist. In our case, with English language, they will be as:

![image](https://github.com/DannyAhmedApex/substrate-sdk-android/assets/108344795/cd1cd703-1834-4843-b71b-7c573dc0ce58)

So, this way final generated mnemonic phrases will be:

No. of mnemonic words generated depends on the size of initial entropy. It follows as:

![image](https://github.com/DannyAhmedApex/substrate-sdk-android/assets/108344795/b5f0f451-6c41-46b8-83c2-8bab30572b1e)

Further to create a binary seed from the generated mnemonics, we use the PBKDF2 function with a mnemonic sentence (in UTF-8 NFKD) used as the password and the string “mnemonic” + passphrase (again in UTF-8 NFKD) used as the salt. The iteration count is set to 2048 and HMAC-SHA512 is used as the pseudo-random function. The length of the derived key is 512 bits (= 64 bytes). This seed can be further used for HD wallet purpose.


Article Link: https://medium.com/coinmonks/mnemonic-generation-bip39-simply-explained-e9ac18db9477































