# Overview of Protection Mechanisms (Week 8)
:contentReference[oaicite:0]{index=0}

## Summary
Week 8 introduces **operating-system level protection mechanisms** and **access control models**. The lecture covers isolation techniques (physical, temporal, logical, cryptographic), memory protection (fences, base/bounds registers, paging), the classical security pipeline (authentication → authorization → accountability), and modern distributed access-control architectures (PEP, PDP, PAP, PIP). You also learn foundational authorization models — Access Control Matrix, ACLs, Capabilities — and major policy frameworks: MAC, DAC, Bell–LaPadula, Biba, RBAC, ABAC. The week concludes with applied models such as the Chinese Wall policy and real-world authorization mechanisms like JWT tokens.

---

## Paragraph Summaries

1. **Operating System Protection**  
   The OS enforces fundamental security mechanisms. It must protect memory, I/O devices, shared programs, and shared data from unauthorized access. (Page 2)

2. **Separation Mechanisms**  
   Protection begins with separation:  
   - *Physical*: separate hardware resources  
   - *Temporal*: run processes at different times  
   - *Logical*: virtual separation through OS abstractions  
   - *Cryptographic*: conceal data/operations; homomorphic encryption can compute on encrypted data (Page 3)

3. **Principles of Protection**  
   Several design approaches exist: do not protect, isolate, share all/share nothing, selective sharing via access limitations or capabilities, and usage control (e.g., DRM). These are generally enforced by a reference monitor. (Page 4)

4. **Fence Register — Memory Protection I**  
   A basic hardware boundary separating OS memory from user processes. A *fence register* stores the lowest memory address user processes may access. (Page 5)

5. **Base/Bounds Registers — Memory Protection II**  
   Base/bounds registers protect in both directions (prevent underflow and overflow). Each process has its own pair, ensuring mutual process isolation. (Page 6)

6. **Paging — Memory Protection III–V**  
   Paging divides memory into fixed-size frames. Page tables define which pages a process may access. Security benefits include restricting access through mapping checks and supporting sharing of pages with different rights across users. (Pages 7–8)

7. **Classic View of Security**  
   Security is structured around identification, authentication, authorization, and accountability — defining who acts, who is allowed to act, and who records actions. (Page 9)

8. **Access Control Model & Reference Monitor**  
   Every access request is checked against a security policy by a *reference monitor*, which mediates all subject–object interactions. (Page 10)

9. **Distributed Reference Monitoring**  
   In distributed systems, resources span multiple machines and administrative domains. Access control evaluation becomes a federation of policies. (Page 11)

10. **Access Control Architecture Elements**  
    Defines **PEP, PDP, PAP, PIP** — core components used in modern systems (e.g., XACML). The diagram on page 13 illustrates relationships between policy management, enforcement, and attribute storage. (Pages 12–13)

11. **Mapping Subjects: IBAC, RBAC, ABAC**  
    Identity-based, role-based, and attribute-based access control differ in granularity and flexibility. Roles represent functions; attributes represent facts about users and context. (Page 14)

12. **Access Control Matrix Model**  
    Defines rights for each subject–object pair; typically sparse. (Page 16)

13. **ACLs and Capabilities**  
    - **ACLs**: rights listed per object; easy to see *who* can access an object.  
    - **Capabilities**: rights listed per subject; easy to see *what* a subject can access.  
    Both are dual representations of the Access Control Matrix. (Pages 17–19)

14. **Security Policies: MAC vs DAC**  
    - **MAC**: system enforces strict policies; users cannot override.  
    - **DAC**: users own resources and define permissions. (Page 21)

15. **Military Access Control & Access Control Lattice**  
    Confidentiality-driven classification models rely on “need-to-know.” The lattice on page 23 illustrates hierarchical classification levels and compartments. (Pages 22–23)

16. **Bell–LaPadula Model (Confidentiality)**  
    Introduces “No Read Up” and “No Write Down” to prevent leaks to lower classifications. Objects slowly drift upward in classification under the *-property. (Pages 24–26)

17. **Bell–LaPadula Implementation Issues**  
    Includes inactive/passive object handling, label immutability (tranquillity principle), and safe initialization. (Page 27)

18. **Biba Integrity Model**  
    Focuses on integrity rather than confidentiality. Introduces “No Read Down” and “No Write Up” to prevent low-integrity data from contaminating high-integrity processes. (Pages 28–29)

19. **Role-Based Access Control (RBAC)**  
    Roles capture organizational functions. Permissions transfer by reassigning roles, not individual rights. Common examples: hospitals, banks, universities. (Page 30)

20. **RBAC Concepts & Rules**  
    Defines active roles, authorized roles, transaction sets, and formal rules for role assignment, authorization, and transaction authorization. Session-based role activation enables controlled use of permissions. (Pages 31–32)

21. **RBAC96 Model**  
    The standard RBAC family:  
    - RBAC0: core model  
    - RBAC1: adds role hierarchies  
    - RBAC2: adds constraints  
    - RBAC3: combines both (full power)  
    Diagram on page 34 shows users, roles, permissions, and sessions. (Pages 33–34)

22. **Attribute-Based Access Control (ABAC)**  
    Decisions depend on subject, object, action, and environment attributes. Implemented via **assertions** (digitally signed statements). (Page 35)

23. **Assertions & Signatures**  
    Assertions contain agent identity and allowed operations. Digital signatures ensure authenticity and integrity. (Pages 36–37)

24. **Sources of Assertions**  
    Assertions may originate from system policy or user credentials. They can form linked chains that imply additional permissions. (Page 38)

25. **ABAC Summary & Inference**  
    Operations are allowed if an assertion directly or indirectly permits them. An inference engine derives new assertions as needed. (Page 39)

26. **Monotonicity in ABAC**  
    Adding assertions never restricts access; deleting them never grants access. This ensures safe distributed use. (Page 40)

27. **ABAC in Practice**  
    Suitable for large distributed systems with decentralized policy creation. Context encoding remains a challenge. (Page 41)

28. **Chinese Wall Model**  
    Prevents conflicts of interest. Subjects (consultants) may access only one company in each conflict class (e.g., banks, oil companies). Diagram on page 42 shows classes and clients. (Page 42)

29. **JWT Authorization**  
    JWT tokens include header, payload, and signature. Payload may contain registered, public, and private claims such as roles. The diagram on page 44 shows encoded vs decoded structure. (Pages 43–44)

---

## Highlights
- 🧱 **Memory protection mechanisms** (fence, base/bounds, paging) form the hardware foundation of OS security.  
- 🔐 **Reference monitor** mediates every access, ensuring policy enforcement.  
- 🧩 **ACLs vs Capabilities** provide dual, complementary models of permission representation.  
- 🛡️ **MAC, DAC, Bell–LaPadula, Biba** define formal confidentiality and integrity rules.  
- 🧑‍💼 **RBAC** models real organizations; **RBAC96** unifies hierarchies and constraints.  
- 🌐 **ABAC** is highly flexible and suited for distributed systems via signed assertions.  
- 🚧 **Chinese Wall** prevents conflicts of interest.  
- 🪪 **JWT tokens** demonstrate modern lightweight authorization.

---

## Multi-Angle Analysis

### Technical Perspective  
Protection spans hardware registers, memory mapping, OS reference monitors, and distributed authorization systems. Formal models (Bell–LaPadula, Biba) define strict mathematical rules for safe information flow.

### Practical Perspective  
Access control scalability varies by model: IBAC creates administrative burden, RBAC mirrors organizational structure well, and ABAC provides flexibility for evolving distributed environments.

### Organizational Perspective  
RBAC aligns with real-world job functions. Chinese Wall captures compliance constraints in consulting and finance industries.

### Threat Perspective  
Improper policy design or missing checks in OS protection layers can enable privilege escalation, unauthorized data flows, or cross-tenant data leakage.

---

## Key Insights
- Strong security begins in *hardware* and continues through OS abstractions.  
- Access control is a combination of **policy definition** and **mechanism enforcement**.  
- Different models suit different environments — no universal best.  
- Formal models clarify how confidentiality and integrity interact with information flow.  
- Distributed systems require **federated** or **attribute-based** authorization.

---

## FAQs

1. **Why is paging helpful for security?**  
   It enforces controlled mapping of memory pages and prevents executing or reading memory not explicitly assigned to a process.

2. **Why choose RBAC over ABAC?**  
   RBAC is simpler, easier to administer, and matches organizational structures; ABAC is more expressive but more complex.

3. **What makes MAC stricter than DAC?**  
   In MAC, the system — not the user — defines policy, preventing accidental or intentional permission leakage.

4. **Why does Biba forbid reading down?**  
   Reading low-integrity data could contaminate high-integrity computations.

5. **What is the advantage of JWTs?**  
   They enable compact, stateless authorization that embeds claims directly in a signed token.

---

## Conclusion
Week 8 provides a deep foundation in **protection mechanisms**, from low-level OS memory safeguards to high-level access control architectures. Understanding these models allows you to design systems that isolate processes, enforce clear policies, prevent improper information flow, and support secure distributed authorization.
