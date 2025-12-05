# Overview of Authentication (Week 7)
:contentReference[oaicite:0]{index=0}

## Summary
Week 7 introduces **authentication** as the process of verifying identity, distinguishing it from authorization, and studying how identities are managed, proven, and maintained over time. The lecture covers authentication factors (knowledge, possession, biometrics), password security, one-time passwords, biometric systems, multi-factor authentication, and the challenges inherent in each method. It also introduces identity management models in distributed systems (identity silos, SSO, federated identity) and explains how authentication protocols such as Kerberos handle secure authentication across networks. Finally, the week examines risks in session management and the role of trusted hardware (TPM) in securing devices from boot to runtime.

---

## Paragraph Summaries

1. **Authentication vs. Authorization**  
   Authentication answers *“Who are you?”*, while authorization answers *“Are you allowed to do that?”*. The two are linked but conceptually separate, and authentication must occur before authorization decisions can be enforced.

2. **Purpose of Authentication**  
   Authentication binds identities to actions, enabling access control and accountability. A verified identity allows systems to associate permissions and audit logs with a specific user or device.

3. **Types of Authentication**  
   Two main categories:  
   - **User authentication** (verifying a person)  
   - **Device authentication** (verifying a machine or hardware identity)  

4. **User Authentication Factors**  
   Authentication can rely on:  
   - Something you *know* (passwords, PINs)  
   - Something you *have* (tokens, smartcards)  
   - Something you *are* (biometrics)  
   Additional types include behaviors (e.g., typing patterns) or actions (signatures). Systems often combine multiple factors for stronger assurance.

5. **Authentication Mechanisms & Attack Points**  
   A typical authentication flow includes enrollment, feature extraction, identification, and matching. Each stage can fail or be attacked, making robust implementation critical.

6. **Password Authentication Models**  
   Passwords remain the most common authentication method. Systems hash passwords and compare stored hashed versions. Security depends on password complexity, uniqueness, and resistance to brute-force and dictionary attacks.

7. **Password Weaknesses & Strength**  
   Passwords are easy to understand and cheap to deploy but often weak in practice. Good passwords are long, complex, and unique—but difficult for humans to remember—creating a usability challenge. Passphrases improve memorability but introduce new trade-offs.

8. **Attacks on Password Entry**  
   Passwords can be stolen through shoulder surfing, packet sniffing, or fake login screens. Trusted paths and one-time passwords mitigate network and interface attacks.

9. **Authentication Tokens (Something You Have)**  
   One-time password (OTP) tokens come in two forms:  
   - **Synchronized generators** that produce time-based codes  
   - **Challenge-response tokens** that compute responses to server-provided challenges  
   Tokens depend on secure key material; leaks can undermine security.

10. **Biometric Authentication**  
   Biometrics identify users through innate physical or behavioral traits. They provide convenience but raise concerns about error rates, spoofing, storage, and revocation.

11. **Biometric Operations**  
   Systems perform enrollment, verification (1:1 matching), or identification (1:N matching). Accuracy varies by biometric type and environmental conditions.

12. **Examples of Biometrics**  
   - **Handwritten signatures**: high error rates and spoofing challenges  
   - **Fingerprints**: widely used but vulnerable without liveness detection  
   - **Face recognition**: versatile, now common in smartphones  
   - **Iris and retina scans**: highly unique but can be fooled by photographs without proper safeguards  
   - **Voice recognition**: convenient for remote authentication but may be vulnerable to high-quality digital recordings

13. **Biometric Error Rates & Practical Impact**  
   Even error rates under 1% become significant at high throughput (e.g., large airports). Adjusting thresholds affects false positives and false negatives, and ROC curves illustrate these trade-offs.

14. **Multi-Factor Authentication (MFA)**  
   MFA combines multiple independent authentication types (password + token, or password + biometric), greatly reducing risk from single-factor compromise.

15. **Identity Management Models**  
   Distributed systems require coordinated identity frameworks. Three models:  
   - **Identity Silos** (each service maintains its own accounts)  
   - **Single Sign-On (SSO)** (central authentication provider)  
   - **Federated Identity Systems** (multiple organizations trust each other)

16. **Authentication Protocols**  
   Protocols secure authentication over networks and protect against relay and replay attacks. They also communicate intention to authenticate.

17. **Kerberos**  
   Kerberos uses symmetric cryptography and a trusted Key Distribution Center (KDC). It authenticates clients and servers on insecure networks via tickets. Weaknesses include ticket theft, replay attacks, and reliance on synchronized clocks.

18. **Ticket Lifetimes & Validation**  
   Kerberos tickets include timestamps and lifetimes. Validation checks ensure the ticket originated from the KDC and is not expired, but stolen tickets can still be reused on the same workstation.

19. **Remote User Authentication Challenges**  
   Users authenticate remotely, requiring strong channel protections (integrity and confidentiality) and device authentication to ensure client trustworthiness.

20. **Session Management**  
   Authentication is performed once, and sessions maintain the authenticated state. Sessions introduce risks such as hijacking, fixation, and insecure storage of session identifiers.

21. **Trusted Platform Module (TPM)**  
   TPM provides hardware-based secure storage, cryptographic operations, and *shielded locations* for sensitive data. This enables device identity, tamper resistance, and secure boot processes.

22. **TPM Architecture & Secure Boot**  
   TPM supports measured boot: each stage of the boot process verifies the next and stores measurements in Platform Configuration Registers (PCRs). This ensures system integrity from startup onward.

---

## Highlights
- 🔐 **Authentication is foundational**: it binds identities to actions and enables accountability.  
- 🧩 **Passwords are ubiquitous but flawed**; passphrases and MFA significantly strengthen authentication.  
- 🪪 **Biometrics offer convenience but introduce error rates, spoofing risks, and non-revocability**.  
- 🌐 **Identity management models shape how authentication works in distributed systems**.  
- 🎫 **Kerberos demonstrates the complexity of secure network authentication** using tickets and time-based controls.  
- 💾 **TPM enables trusted boot and device integrity**, ensuring authentication begins on a secure foundation.

---

## Multi-Angle Analysis

### Technical Perspective
Authentication spans human factors, device trust, cryptography, and protocol design. Password hashing, token synchronization, ROC curves, and TPM PCR extensions illustrate the interplay between hardware, software, and statistics.

### Practical Perspective
Usability constraints shape authentication: too much complexity harms adoption, too little security invites breaches. Biometrics are convenient but must be evaluated in context (error rates, spoofability, throughput).

### Organizational Perspective
Identity silos are easy to deploy but scale poorly. SSO and federated identity models simplify management but increase reliance on central authorities.

### Threat Perspective
Attacks include shoulder surfing, keylogging, phishing, relay attacks, ticket replay, and session hijacking. Strong authentication must consider adversaries at both network and device levels.

---

## Key Insights
- Authentication systems must balance **security**, **usability**, and **scalability**.  
- **Error rates matter**, especially at large scale—biometric systems must be tuned carefully.  
- **Session management is part of authentication**, not an afterthought.  
- **Hardware roots of trust** (like TPM) are essential for securing devices before authentication even occurs.  
- **Federated identity changes trust boundaries**, requiring careful coordination between organizations.

---

## FAQs

1. **Why are passwords still so widely used?**  
   They are cheap, simple, universally understood, and require no extra hardware—despite their weaknesses.

2. **Why can’t biometrics replace passwords entirely?**  
   Biometrics can be stolen, spoofed, or produce false matches. They also cannot be reset if compromised.

3. **How does SSO improve authentication?**  
   It centralizes authentication, reducing repeated logins and improving management but increases reliance on the identity provider.

4. **What makes Kerberos secure?**  
   It uses encrypted tickets and a trusted KDC, avoiding password reuse across services. However, tickets must be protected from theft.

5. **Why is TPM important for authentication?**  
   TPM creates a hardware-based root of trust, ensuring that authentication occurs on a system whose integrity can be verified from boot onward.

---

## Conclusion
Week 7 provides a deep exploration of how systems establish and maintain trust in identities. From classical passwords to modern biometrics, from SSO systems to Kerberos, and from session management to trusted hardware, authentication emerges as a multifaceted problem combining human behavior, protocol design, and system integrity. Understanding these components is essential for building secure, scalable, and reliable systems.
