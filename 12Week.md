# Overview of Software Security & Malware (Week 12)
:contentReference[oaicite:0]{index=0}

## Summary
Week 12 explores **software security** with a focus on **malware types**, **infection symptoms**, **basic defenses**, and **software vulnerabilities**. The lecture distinguishes targeted attacks from opportunistic ones, explains how malware infiltrates systems, and examines common forms such as ransomware, worms, viruses, spyware, adware, logic bombs, and trojans. It continues with practical guidance for defending against malware, recovering from infection, and improving long-term security. The second half of the week introduces major software vulnerabilities, including SQL injection, cross-site scripting (XSS), and buffer overflows, emphasizing the importance of sanitizing input, isolating privileges, and following secure coding practices.

---

## Paragraph Summaries

1. **Attack Avenues**  
   Systems are attacked either because they are *deliberately targeted* (political, economic, strategic reasons) or as *targets of opportunity* where attackers search for unpatched vulnerabilities. Preventing attacks begins with minimizing vulnerabilities through patching and configuration. (Pages 4–6)

2. **Malware Definition & Purposes**  
   Malware includes any code designed to harm, exfiltrate, spy on, or take control of systems. It often installs covertly and may delete files, open backdoors, or establish control channels. (Page 9)

3. **Ransomware**  
   Ransomware encrypts files to extort payment. Recovery requires backups, but deeply penetrating ransomware like NotPetya may make recovery nearly impossible. Examples include CryptoLocker, WannaCry, and NotPetya. (Pages 10–12)

4. **WannaCry Case Study**  
   A global 2017 worm-based ransomware that infected hundreds of thousands of systems across ~150 countries within four days, costing billions in damage. (Page 11)

5. **NotPetya & Maersk**  
   NotPetya masqueraded as ransomware but was designed purely for destruction—irreversibly corrupting master boot records. Maersk lost access to tens of thousands of machines, requiring a full rebuild costing $300M+. (Page 12)

6. **Trojans**  
   Trojans disguise malicious functions inside seemingly legitimate software. Because they require a user to install them, attackers rely on deception. (Page 13)

7. **Worms**  
   Worms autonomously propagate across networks without user assistance. They exploit vulnerabilities, determine which hosts are vulnerable, and spread rapidly (e.g., Code Red, SQL Slammer). (Pages 14–15)

8. **Viruses**  
   Viruses attach themselves to executable files and propagate when infected programs run. Modern viruses may use polymorphism or anti-analysis techniques to evade detection. (Pages 17–19)

9. **Botnets & DDoS**  
   Malware can turn systems into *zombies*, controlled remotely to form botnets used for attacks. The Mirai botnet caused a ~1.2 Tbps DDoS attack in 2016 by compromising IoT devices with default passwords. (Pages 20–21)

10. **Crypto-Malware**  
    Instead of encrypting files, crypto-mining malware steals CPU resources to mine cryptocurrency, threatening availability. (Page 22)

11. **Backdoors**  
    Hidden features allow privileged actions, often installed by insiders or attackers. They may be benign (emergency access) or malicious (persistence mechanisms). (Page 23)

12. **Logic Bombs**  
    Malicious code triggered by specific events (time, conditions). An example is the Omega Engineering incident, where a disgruntled employee inserted code to wipe critical files. (Pages 24–26)

13. **Insider Attack Defenses**  
    Prevention includes eliminating single points of failure, code walkthroughs, archiving, limiting permissions, physical controls, and behavior monitoring. (Page 27)

14. **Spyware & Keylogging**  
    Spyware monitors user activity, collects keystrokes, captures screens, and exfiltrates data. (Pages 28–29)

15. **Adware**  
    Adware displays unwanted ads by hijacking user devices and is often bundled with free software. (Page 30)

16. **Malware Defenses**  
    Core defenses:  
    - Up-to-date antivirus  
    - Regular patching  
    - Automatic backups  
    These counter most known malware vectors. (Page 31)

17. **Symptoms of Infection**  
    Signs include slow device performance, unexpected data usage, pop-ups, crashes, unsolicited messages, unknown programs, disabled security tools, locked files, and browser redirects. (Pages 32–33)

18. **Responding to Infection**  
    Guidance includes removing suspicious apps, disconnecting from networks, scanning with antivirus, enabling safe mode, contacting banks, changing passwords, warning contacts, and re-securing devices. (Pages 35–37)

19. **Theoretical Limits: Virus Detection**  
    Virus detection is formally undecidable (Cohen, 1987). No program can perfectly determine whether arbitrary code is a virus — paralleling the Halting Problem. (Page 38)

20. **Top 25 SW Vulnerabilities**  
    CWE’s Top 25 lists dangerous software weaknesses such as injection flaws, buffer overflows, and improper input validation. They highlight avoidable yet common developer mistakes. (Pages 39–40)

21. **SQL Injection Attacks**  
    Poor input validation allows attackers to manipulate SQL queries, enabling data extraction, modification, or deletion. Examples include returning all records or wiping the database. Mitigation involves input sanitization, strong typing, and least privileges. (Pages 41–44)

22. **Cross-Site Scripting (XSS)**  
    Occurs when user input is embedded into webpages without sanitization, enabling malicious JavaScript to run under the site’s domain. Prevention requires filtering input, understanding encoding, and isolating untrusted content. (Pages 45–46)

23. **Buffer Overflows**  
    Overflows occur when programs write beyond allocated memory, potentially overwriting return addresses and enabling code injection. Examples illustrate stack layouts and how attackers insert shellcode. Defenses include stack canaries, safe languages, and static analysis. (Pages 47–53)

24. **Conclusions**  
    Software security is subtle — small errors can be catastrophic. Developers must follow engineering practices, formal reasoning, and verification techniques. (Page 54)

---

## Highlights

- 💥 **Malware is diverse**: ransomware, worms, viruses, spyware, botnets, backdoors, trojans, crypto-malware, logic bombs.  
- 🛡️ **Defense relies on patching, antivirus, and reducing attack surfaces**.  
- 🚨 **Infection symptoms** provide early detection opportunities.  
- 🧩 **SQL Injection, XSS, and buffer overflows** are classic yet still widespread software vulnerabilities.  
- 🧠 **Virus detection is theoretically impossible to perfect**, requiring layered defenses instead.  
- 👥 **Insider threats** (logic bombs, backdoors) highlight the importance of organizational controls.

---

## Multi-Angle Analysis

### Technical Perspective  
Software security spans malware analysis, OS-level protections, database integrity, memory safety, and secure coding. Vulnerabilities arise from failure to validate input, improper memory management, and weak operational controls.

### Organizational Perspective  
Insider attacks and poor patch management reveal gaps in governance. Policies are needed for code reviews, privilege separation, and software inventory tracking.

### Practical Perspective  
Users must recognize signs of infection, maintain good hygiene (updates, backups, strong passwords), and act quickly to limit damage.

### Threat Perspective  
Attackers automate exploitation (worms, botnets), weaponize cryptography (ransomware, crypto-mining), and leverage human error (trojans, SQL injection). Legacy systems and IoT devices are prime targets.

---

## Key Insights

- Small coding errors can become severe vulnerabilities under adversarial pressure.  
- Patching is one of the most impactful defenses.  
- Malware increasingly aims for stealth, persistence, and monetization.  
- SQL injection and XSS emphasize the universal rule: **all input is hostile until proven otherwise**.  
- Buffer overflows continue to matter despite decades of research because unsafe languages remain widespread.  
- Insider defenses require review processes, access limits, and monitoring.

---

## FAQs

1. **Why is patching so important?**  
   Because most malware exploits known vulnerabilities that already have fixes.

2. **Why can’t antivirus detect everything?**  
   Malware authors use polymorphism, obfuscation, and theoretical limits mean perfect detection is impossible.

3. **How does SQL injection cause total compromise?**  
   By injecting commands that alter or extract entire databases through improperly sanitized inputs.

4. **Why are buffer overflows dangerous?**  
   They give attackers control over execution flow, enabling code injection under the program’s privileges.

5. **What is the best general malware defense?**  
   Layered controls: updated software, antivirus, backups, and minimizing attack surfaces.

---

## Conclusion
Week 12 reveals the complexity and fragility of software security. Malware exploits weaknesses in systems and users, while software vulnerabilities arise from design oversights, unsafe coding, and failure to validate inputs. By understanding attack mechanisms, applying rigorous engineering practices, and maintaining strong operational defenses, organizations and developers can significantly reduce risk — even though perfect security remains unattainable.
