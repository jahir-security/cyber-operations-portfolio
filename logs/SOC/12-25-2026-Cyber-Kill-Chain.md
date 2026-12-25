# Cyber Kill Chain - [12-25-2026]

## What This Covers

This room introduces the Cyber Kill Chain framework and explains how an attack can progress from gathering information about a target to achieving the attacker's objective. It helped me understand the different stages of an attack and how defenders can use them to recognise and interrupt malicious activity.

## Key Concepts

- **Cyber Kill Chain:** A framework that breaks an attack into seven stages: Reconnaissance, Weaponization, Delivery, Exploitation, Installation, Command and Control, and Actions on Objectives.
- **Reconnaissance:** The information-gathering stage. Attackers may use publicly available information, also known as OSINT, to learn about their targets.
- **Weaponization and Delivery:** Attackers prepare a malicious payload and choose how to deliver it. Common examples include malicious documents, phishing emails, and infected websites.
- **Exploitation:** The attacker takes advantage of a vulnerability to execute malicious code or gain access to a system.
- **Installation:** The attacker tries to maintain access, for example, by installing a backdoor or web shell.
- **Command and Control (C2):** Communication between a compromised system and the attacker's infrastructure. This can happen through protocols such as HTTP, HTTPS, or DNS.
- **Actions on Objectives:** The attacker carries out their final goals, which may include stealing data, moving through the network, or damaging systems.
- **Limitations:** The traditional Cyber Kill Chain does not cover every modern attack scenario. It is useful alongside frameworks such as MITRE ATT&CK and Unified Kill Chain.

## Commands/Tools Used

### Practical Exercises

- Reviewed examples of techniques used at different stages of the Cyber Kill Chain.
- Completed a practical exercise based on the Target data breach, placing the given attack techniques into their relevant stages of the framework.

## What I Learned

I learned how an attack can develop through different stages instead of looking at it as one single event. The Cyber Kill Chain helped me connect activities such as information gathering, phishing, exploiting vulnerabilities, maintaining access, and communicating with an external server.

The reconnaissance section also introduced me to OSINT and how publicly available information can help attackers understand their targets. I also learned some common ways attackers maintain access, such as using backdoors and web shells, and how C2 communication allows them to control compromised systems.

The Target breach exercise was useful because I had to look at different attack techniques and place them in the appropriate stages of the framework. It helped me understand how the stages relate to an actual incident.

One important point from this room is that the Cyber Kill Chain has limitations. Modern attacks do not always follow a simple sequence, and the traditional framework does not cover everything, such as insider threats. That's why it is useful to study it alongside other frameworks like MITRE ATT&CK.

Overall, this room gave me a better understanding of how attacks progress and how defenders can use that understanding to identify suspicious activity and stop an attack before it reaches its objective.
