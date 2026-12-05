# Systems as Attack Vectors - [12-05-2026]

## What This Covers

This room focuses on how attackers target computer systems and why protecting them is just as important as protecting the people who use them. It covers common ways systems get compromised, including vulnerable software, insecure configurations, and supply chain attacks. It also introduces the measures an organisation can take to reduce these risks and the role of a SOC analyst in identifying and responding to them.

## Key Concepts

- **Systems as Attack Targets:** Attackers do not always need to trick a user to gain access. They can directly target servers, laptops, cloud platforms, and other systems. Compromising one important system, such as a mail server, can affect many users.
- **Human-Led Attacks:** Users can unintentionally expose systems by connecting unknown USB devices, downloading malicious software, or reusing weak passwords.
- **Software Vulnerabilities:** A vulnerability is a weakness in software that an attacker can exploit. A vulnerability that is discovered and exploited before a fix is available is known as a zero-day.
- **CVE:** Once a vulnerability becomes publicly known, it may receive a Common Vulnerabilities and Exposures (CVE) identifier. This helps defenders and security teams identify and track it.
- **Patching:** Software vendors release patches to fix known vulnerabilities. When a patch is not yet available, temporary measures such as restricting access to trusted IP addresses or using IPS and WAF rules can help reduce exposure.
- **Misconfigurations:** These are security weaknesses caused by incorrect system settings rather than software bugs. Examples include default or weak passwords, unrestricted access, and improperly configured cloud resources.
- **Supply Chain Attacks:** Attackers compromise trusted software, applications, or libraries so that malicious code reaches the organisations using them. The SolarWinds and 3CX incidents were discussed as examples.
- **Vulnerability Scanning:** Helps identify weaknesses such as outdated software and default passwords.
- **Penetration Testing:** An authorised security assessment in which testers simulate attacks to find weaknesses in systems.
- **Configuration Audits:** Involve reviewing system settings against security best practices, such as CIS benchmarks.
- **System Protection Measures:** Patch management, IT staff training, network restrictions, and antivirus protection help reduce the chances of systems being compromised.

## Commands/Tools Used

This room mainly focused on understanding system attacks, vulnerabilities, and defensive measures. It did not involve specific command-line tools.

### Practical Exercises

- **Systems at Risk:** Reviewed different systems and their security risks through the TryHackMe security dashboard.
- **Remediation Plan:** Worked through the remediation challenge by selecting suitable security measures to protect the systems.

## What I Learned

I learned that attackers can target systems directly, without depending on someone making a mistake. A compromised system can also have a much bigger impact than expected. For example, gaining access to one employee's mailbox is different from compromising the mail server that stores thousands of mailboxes.

The sections on vulnerabilities and misconfigurations helped me understand the difference between the two. A vulnerability is a weakness in the software itself, while a misconfiguration happens because a system has been set up incorrectly. They need different responses: vulnerabilities generally require patches, whereas misconfigurations need to be corrected in the system settings.

The supply chain section was also important because it showed that trusted software is not automatically safe. If an application or one of its dependencies is compromised, the organisations using it can also be affected.

In the practical exercises, I had to review systems at risk and choose suitable remediation measures. This helped me connect the risks discussed in the room with defensive actions such as patch management, network protection, antivirus protection, and better configuration practices.

One thing I understood about the SOC analyst's role is that protecting systems is not always the analyst's direct responsibility. However, recognising these weaknesses, monitoring for signs of exploitation, and communicating the findings to the IT team are important parts of keeping an organisation secure.

Overall, this room helped me understand common ways systems are compromised and why prevention, monitoring, and proper remediation need to work together.
