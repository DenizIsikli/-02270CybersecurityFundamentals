# Overview of Administering Security (Week 10)
:contentReference[oaicite:0]{index=0}

## Summary
Week 10 focuses on **security administration**, emphasizing the processes, policies, and organizational structures needed to maintain security over time. The lecture introduces security planning, policy formulation, physical security, user awareness, and comprehensive **risk management**. It highlights how security requires continual vigilance, top-management support, practical policy design, and systematic procedures for evaluating threats and controls. The final part addresses risk analysis frameworks, cost evaluation, and governance standards such as ISO 27000, NIST SP 800, and CIS Controls.

---

## Paragraph Summaries

1. **Four Areas of Security Administration**  
   Security administration includes:  
   - **Security planning** (preparing for failure, defining goals, planning evolution)  
   - **Security policy definition & enforcement**  
   - **Physical security** (protection of environment, equipment, and facilities)  
   - **Risk analysis** (threat identification and cost–benefit evaluation)  
   (Page 2)

2. **Security Planning Process**  
   The diagram on page 3 shows the pipeline:  
   Requirements → Security Plan → Policies → Controls.  
   Planning ensures alignment between needs, constraints, and mechanisms.

3. **Security Plan Contents**  
   A plan defines goals, baselines, requirements, recommended controls, accountability assignments, implementation timelines, and review processes. (Page 4)

4. **Security Policy and Management Support**  
   Effective policies require *top management support*. The CEO must “walk the talk,” allocating resources and reinforcing compliance. User inconvenience must be balanced with real security benefits. (Page 5)

5. **Policy Content**  
   A policy must state goals (CIA properties), define responsibility (IT, finance, dedicated risk committee), and include an access-control policy specifying who gets access, to what, and under what conditions. (Page 6)

6. **Security Requirements Qualities**  
   Requirements must be correct, consistent, complete, realistic, necessary, verifiable, and traceable to controls. (Page 7)

7. **Responsibility for Implementation**  
   Responsibilities vary by role: users secure their PCs, project leaders protect project assets, managers oversee compliance, DBAs manage database security. Someone must monitor vulnerabilities and deploy controls. (Page 9)

8. **Commitment to Security Plan**  
   Acceptance across the organization is essential. Awareness programs ensure users understand the purpose of controls. Policies must evolve with changing environments. (Page 10)

9. **Writing Security Policies**  
   Policies help identify sensitive assets, clarify responsibilities, guide employees, and promote awareness. Their audience includes users, owners, and beneficiaries. (Page 11)

10. **Security Policy Structure**  
    Policies define their purpose, list protected resources, and state the nature of protection—who has access and how it is granted or denied. (Page 12)

11. **Good Policy Characteristics**  
    Policies should be comprehensive (coverage), stable yet adaptable (durability), realistic, and useful so they are not ignored. (Page 13)

12. **Physical Security**  
    Physical risks include break-ins, theft, espionage, natural disasters, power loss, communication outages, human vandals, and signal interception. Images on pages 13–18 illustrate these risks. (Pages 13–18)

13. **Natural Disasters & Availability Threats**  
    Floods, fires, storms, and earthquakes threaten availability; some allow preparation, others do not. Fire damage includes smoke, and firefighting introduces water hazards. (Page 15)

14. **Power & Communication Loss**  
    UPS systems allow controlled shutdown; generators provide backup power. Surge suppressors mitigate electrical instability. Multiple ISPs reduce communication risk but can be constrained by infrastructure monopolies. (Page 16)

15. **Data Center Dependability Tiers**  
    The table on page 17 shows Tiers I–IV, from minimal redundancy (Tier I) to full fault tolerance and continuous cooling (Tier IV). (Page 17)

16. **Human Vandals & Theft**  
    Physical access controls include guards, locked server rooms, RFID cards, biometrics, and theft deterrents. Examples include MI5 laptop losses and university encryption requirements. (Page 18)

17. **Interception & Disposal Risks**  
    Sensitive media must be shredded, overwritten, smashed, degaussed, or otherwise securely destroyed. Tempest protections reduce electromagnetic leakage. (Page 19)

18. **User Awareness & Usability**  
    According to Deloitte, *91% of cyberattacks begin with phishing*. Traditional advice (“don’t click links”) is unrealistic; guidance must be more actionable. Page 20 illustrates ambiguous email cues and usability failures. (Page 20)

19. **Form Follows Function**  
    Real-world examples (B-17 cockpit panel) show that usable design dramatically reduces mistakes. Security must follow the same principle. (Page 22)

20. **Basics of Risk Management**  
    The diagram on page 24 outlines the cycle:  
    Risk Identification → Analysis → Evaluation → Control (reduction/acceptance) → Review.

21. **Risk Analysis Concepts**  
    Risk = cost × likelihood. Strategies include avoidance, transfer (insurance), and acceptance. Risk leverage compares benefits of control against cost. (Page 25)

22. **Difficulties in Measuring Risk**  
    Predicting future attacks is uncertain; many assets lack market value; benefit measurements rely on subtracting approximate quantities, making precision difficult. (Page 26)

23. **Risk Levels**  
    Instead of false precision, use qualitative levels (High/Medium/Low) or matrices (3×3, 5×5). Page 27 illustrates ambiguous matrix results. (Page 27)

24. **Risk Analysis Steps**  
    Identify assets → find vulnerabilities → estimate exploitation likelihood → compute annual loss → evaluate controls & costs → estimate savings. Illustrated clearly on page 28. (Page 28)

25. **Asset Identification**  
    Assets include hardware, software, data, people, documentation, and supplies. (Page 29)

26. **Vulnerability Identification**  
    A matrix categorizes how errors, insiders, outsiders, and disasters impact confidentiality, integrity, and availability for each asset class. (Page 30)

27. **Fault Tree Analysis**  
    Graphically maps failure causes (e.g., “file lost” due to media damage, theft, program error). (Page 31)

28. **Likelihood Estimation**  
    Assign probabilities to each branch of the fault tree—example values on page 32 range from 0.03 to 0.38. (Page 32)

29. **Expected Annual Loss**  
    Risk categories include safety-critical, mission-critical, costly, and negligible. Credit card fraud is provided as an example of accepted risk. (Page 33)

30. **Measuring Costs**  
    Hidden costs include downtime, legal obligations, reputational damage, psychological stress, and long-term business impact. (Page 34)

31. **Governance & Standards**  
    Major frameworks include:  
    - **ISO 27000 series** for ISMS  
    - **NIST SP 800** and the NIST Cybersecurity Framework  
    - **CIS Critical Security Controls** (v8)  
    These provide structured best practices for security governance. (Page 35)

---

## Highlights

- 🧭 **Security administration is a continuous process**, requiring planning, monitoring, and updating.  
- 📜 **Security policies shape organizational behavior** and must be realistic, inclusive, and endorsed by leadership.  
- 🧱 **Physical security is foundational**, covering environments, equipment, and disposal practices.  
- 🧠 **User awareness and usability are essential**, especially to mitigate phishing and human error.  
- 📊 **Risk management formalizes uncertainty**, enabling organizations to prioritize controls logically.  
- 📚 **Governance frameworks (ISO/NIST/CIS)** provide structure and external validation.

---

## Multi-Angle Analysis

### Technical Perspective  
Topics span hardware risks, environmental threats, fault-tree modeling, and reliability engineering. Risk measurement methods emphasize uncertainty and the pitfalls of attempting over-precision.

### Organizational Perspective  
Leadership commitment, awareness training, and governance committees shape the security culture. Responsibilities are distributed across teams, emphasizing accountability.

### Practical Perspective  
Policies must be usable, understandable, and adaptable. Physical controls, power redundancy, and disposal procedures mitigate frequently overlooked real-world risks.

### Economic Perspective  
Risk analysis balances cost vs. benefit, evaluating annual loss expectations and the financial viability of controls. Many costs (reputation, trust) are intangible but critical.

---

## Key Insights

- Good security policy requires leadership endorsement and user participation.  
- Awareness training is crucial — users are often victims, not culprits.  
- Risk calculations guide where to invest resources, even when uncertainty is high.  
- Standards provide repeatable frameworks, preventing ad-hoc or inconsistent security practices.  
- Physical and administrative controls are as important as technical ones.

---

## FAQs

1. **Why must the CEO support security policies?**  
   Because enforcement often conflicts with business goals and requires resources; visible leadership ensures adoption.

2. **Why not make highly detailed risk measurements?**  
   They give a false sense of precision; qualitative models often communicate priorities better.

3. **How do organizations pick controls?**  
   By comparing expected annual loss with the cost and effectiveness of potential controls — maximizing risk leverage.

4. **Why is usability part of security administration?**  
   Because insecure user behavior often stems from confusing or unrealistic requirements.

5. **What frameworks help structure administration?**  
   ISO 27000, NIST SP 800, and CIS Controls offer widely accepted guidance and standards.

---

## Conclusion
Week 10 emphasizes that **security is an organizational discipline**, not just a technical one. Through planning, policy design, physical protection, awareness training, and structured risk analysis, organizations can create sustainable security programs that evolve with threats and technology. Governance frameworks ensure consistency and provide a roadmap for continual improvement.
