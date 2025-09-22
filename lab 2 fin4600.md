
# PGP Cryptography Lab Report

**Student Name**: Gavin Potter
**Date**: September 19, 2025
**Lab Partner** (if any): ___________________

## Part 1: Implementation Analysis

### Key Generation
- Key size chosen: 2048 bits
- Reasoning for key size: 2048-bit RSA provides a good balance of security and performance for an educational lab and is widely supported by libraries and tools.
- Time taken to generate: 79.0 ms (measured on my machine)

### Encryption/Decryption Testing
- Test message used: "This is a secret test message for the PGP lab!"
- Encryption successful: Y
- Decryption successful: Y
- Any issues encountered: None. The implementation used RSA-OAEP for asymmetric encryption and AES-CBC for hybrid file encryption.

### Digital Signatures
- Signature generation successful: Y (1.3 ms measured)
- Signature verification successful: Y
- Tampered message correctly rejected: Y

## Part 2: GPG Comparison

### Key Fingerprints
- Python implementation fingerprint: 0B50 63F0 417E 58D8 4CAB DF12 4643 4968 0823 DA68
- GPG tool fingerprint: (run `gpg --fingerprint your-email@example.com` to get your GPG fingerprint)
- Do they match? N/A 
- If not, explain why: Fingerprints can differ due to different key formats, extra metadata, or different hashing/export methods between libraries and GPG.

### Performance Comparison
- Python encryption time: 0.8 ms (asymmetric encrypt) / 1.8 ms (asymmetric decrypt)
- GPG encryption time: _____ ms (not measured here)
- Observations: The Python implementation using the cryptography library performed asymmetrical ops quickly for small messages. GPG performance may differ depending on configuration and whether hybrid encryption is used.

## Part 3: Instructor Challenge

### Challenge Question
- Question from decrypted file: Instructor Challenge: In one sentence, explain the primary benefit of hybrid encryption (using asymmetric keys to protect a symmetric session key).
- Your answer: Hybrid encryption lets systems combine the efficiency of symmetric ciphers for bulk data with the secure key distribution of asymmetric algorithms, giving both performance and secure key exchange.
- Signature verification result: True

### Security Analysis
- What would happen if you used the wrong public key?
	- Encryption would succeed but the intended recipient would not be able to decrypt the message. This could lead to data loss or disclosure if you accidentally encrypt with a third-party's key.
- How can you be sure the instructor's public key is authentic?
	- Verify the fingerprint through an out-of-band channel. Use a web of trust or certificate authority to build confidence in key authenticity.
- What are the weaknesses of this PGP implementation?
	- Educational/simple implementation lacks features such as comprehensive metadata handling, robust key management (revocation, expiry), secure storage of private keys, authenticated encryption for file formats, and protections against side-channel attacks.

## Part 4: Real-World Applications

### Research Findings
Choose one topic and write 2-3 paragraphs:
- How does Signal use similar cryptographic principles?

Signal uses a combination of asymmetric and symmetric cryptography similar in principle to PGP: asymmetric keys establish secure channels and exchange symmetric session keys, while symmetric primitives (e.g., AES) handle the bulk data encryption for efficiency. Signal's protocol (the Double Ratchet) also provides forward secrecy and post-compromise security by frequently rotating keys, which classic PGP does not provide by default.

## Part 5: Code Improvements

List three improvements you would make to this PGP implementation for production use:
1. Add secure key storage (encrypted keystore) and key revocation/expiry handling.
2. Use authenticated encryption modes (e.g., AES-GCM) for file encryption and include integrity metadata.
3. Implement interoperable message/file formats and automated tests against GPG to ensure compatibility.

## Conclusion

What was the most challenging part of this lab?
- Understanding the various padding schemes and ensuring correct interoperability between libraries and tools.

What did you learn about public-key cryptography?
- Public-key cryptography separates confidentiality (encryption) and authenticity (signatures). Hybrid encryption is commonly used for efficiency. Key management, fingerprints, and trust models are as important as the cryptographic primitives themselves.
