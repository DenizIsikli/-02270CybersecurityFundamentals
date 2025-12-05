# Overview of Cryptography I

## Summary
This week introduces cryptography as a core component of data security. It explains how cryptographic tools protect confidentiality, integrity, authenticity, and non-repudiation. The lecture covers the major categories of cryptographic primitives — symmetric encryption, asymmetric encryption, hash functions, message authentication codes, and digital signatures — along with their purposes and limitations. It stresses the importance of using well-studied algorithms, understanding security goals before selecting mechanisms, and avoiding reliance on secret algorithms.

## Paragraph Summaries

1. **What Cryptography Can Do**  
   Cryptography is a versatile tool used to keep information secret, protect message integrity, authenticate users, and secure shared secrets during communication. It complements but does not replace other security controls. :contentReference[oaicite:0]{index=0}

2. **Steganography, Codes, and Ciphers**  
   Steganography hides the existence of a message, codes replace symbols with predefined alternatives, and ciphers scramble meaning so that only intended parties can read it. Modern security relies primarily on ciphers. :contentReference[oaicite:1]{index=1}

3. **Cipher = Algorithm + Key**  
   A cipher consists of an algorithm and a key. Security must depend solely on the secrecy of the key, not the secrecy of the algorithm — an idea formalized by Kerckhoffs's Principle. :contentReference[oaicite:2]{index=2}

4. **Building Blocks of Cryptography**  
   Symmetric ciphers use a shared key; asymmetric ciphers use separate public and private keys; hash functions produce fixed-length digests; MACs combine hashes with shared secrets; and digital signatures verify authenticity and non-repudiation. :contentReference[oaicite:3]{index=3}

5. **Symmetric Cryptography**  
   Encryption and decryption use the same key. It is efficient and widely used for bulk data protection but requires secure key distribution. :contentReference[oaicite:4]{index=4}

6. **One-Time Pads**  
   A theoretical perfect-security method using a truly random, non-repeating key stream. Provides information-theoretic security but is impractical due to key distribution and storage requirements. :contentReference[oaicite:5]{index=5}

7. **Block vs. Stream Ciphers**  
   Block ciphers encrypt fixed-size blocks (e.g., AES), while stream ciphers generate keystreams to encrypt data bit-by-bit or byte-by-byte. Block ciphers can be turned into stream ciphers via specific modes. :contentReference[oaicite:6]{index=6}

8. **Modes of Operation**  
   Modes define how block ciphers handle data longer than one block. ECB is insecure due to pattern leakage; CBC introduces chaining to hide structure; CTR turns block ciphers into stream-like encryptors and allows parallelism. :contentReference[oaicite:7]{index=7}

9. **Characteristics of Good Ciphers**  
   Based on Shannon’s guidelines: simple implementation, manageable key complexity, limited error propagation, and minimal expansion of ciphertext size. :contentReference[oaicite:8]{index=8}

10. **Security of Cryptosystems**  
   Cryptosystems are attacked at the cipher level, key level, or protocol level. Most systems provide computational security, where security corresponds to the effort required for the best known attack. :contentReference[oaicite:9]{index=9}

11. **Cryptanalysis Types**  
   Includes ciphertext-only, known-plaintext, chosen-plaintext, and adaptive chosen-plaintext attacks, along with practical attacks such as coercion-based key extraction. :contentReference[oaicite:10]{index=10}

12. **Key Attacks**  
   Key space attacks include brute force on short keys, weaknesses in key generation, and attacks on key storage and distribution. Secure key management is essential. :contentReference[oaicite:11]{index=11}

13. **Asymmetric Cryptography**  
   Uses mathematically linked but distinct keys. Provides confidentiality and authentication but is slow and unsuitable for large data volumes. Typically used for key exchange. :contentReference[oaicite:12]{index=12}

14. **Asymmetric Algorithms**  
   RSA is based on factoring difficulty; Diffie-Hellman and elliptic-curve variants rely on discrete logarithm problems. Asymmetric schemes require randomization to prevent message-guessing attacks. :contentReference[oaicite:13]{index=13}

15. **Hash Functions**  
   Hash functions produce fixed-length digests and must resist preimage and collision attacks. They are used for integrity, indexing, and input reduction. Modern standards include SHA-2 and SHA-3. :contentReference[oaicite:14]{index=14}

16. **MACs and Digital Signatures**  
   MACs provide integrity and authenticity using a shared secret; digital signatures provide integrity, authenticity, and non-repudiation using private-key signing and public-key verification. Typically the signature is applied to the hash of a message to reduce computational cost. :contentReference[oaicite:15]{index=15}

17. **Security Levels**  
   Security strength is measured by the computational effort required for the best known attack. Typical levels include 128-bit (standard) and 256-bit (high security). Asymmetric algorithms require much larger key sizes for equivalent security. :contentReference[oaicite:16]{index=16}

18. **Key Points to Remember**  
   Understand protection goals before choosing mechanisms. Avoid designing custom primitives and rely on standardized, analyzed algorithms. Know how to apply cryptographic tools securely and be aware of their limitations and pitfalls. :contentReference[oaicite:17]{index=17}

## Highlights
- 🔑 **Kerckhoffs’s Principle**: Security must rely on keys, not secret algorithms.  
- 🧱 **Core Primitives**: Symmetric and asymmetric encryption, hash functions, MACs, and digital signatures.  
- 🚫 **ECB Warning**: Reveals patterns and should not be used for sensitive data.  
- 🔍 **Cryptanalysis Awareness**: Understanding attack models is essential for secure system design.  
- 📏 **Security Levels**: Key lengths must match the desired protection strength.

## Multi-Angle Analysis

- **Technical Perspective**: Shows how encryption, hashing, and signatures operate conceptually and what properties they provide.  
- **Practical Perspective**: Highlights the importance of proper key management, secure modes of operation, and reliance on standardized algorithms.  
- **Operational Perspective**: Emphasizes selecting cryptographic mechanisms based on concrete security goals rather than assumptions of “secure communication.”  
- **Human Perspective**: Demonstrates that attacks often exploit keys, protocols, or human behavior rather than the underlying algorithms.

## Key Insights

- Cryptography solves specific problems; it is not a universal security solution.  
- Proper use depends on clearly defined protection goals.  
- Secure algorithms can still fail through poor key management or insecure modes.  
- Strong security requires matching algorithms, key sizes, and modes to the threat environment.  
- Avoiding outdated primitives (DES, SHA-1, ECB) is essential for modern security.

## FAQs

1. **Why is the secrecy of algorithms discouraged?**  
   Because attackers are assumed to know the algorithm; only keys must remain secret.

2. **Why can’t asymmetric encryption handle large data efficiently?**  
   It is computationally expensive and therefore mainly used for key exchange or small data blocks.

3. **Why is ECB insecure?**  
   It reveals structural patterns in plaintext, allowing adversaries to infer information even without decrypting.

4. **What is the purpose of a hash function?**  
   To create a fixed-length digest that uniquely represents data and supports integrity checks.

5. **How do MACs differ from digital signatures?**  
   MACs require a shared secret and provide integrity + authenticity; signatures use private/public keys and additionally provide non-repudiation.

## Conclusion
Week 2 establishes the theoretical foundation of cryptography by defining its major building blocks, the properties they provide, and the attack models they must withstand. Understanding these concepts is essential before applying cryptographic tools in real systems. Proper key management, secure modes of operation, and clear security objectives are critical for building trustworthy communication and storage mechanisms.
