# Introduction to SOAR - [12-23-2026]

## What This Covers

This room introduces Security Orchestration, Automation, and Response (SOAR) and explains how it helps a SOC team handle security alerts more efficiently. It covers the problems faced by traditional SOCs, how SOAR connects different security tools, and how playbooks can automate repetitive investigation and response tasks.

## Key Concepts

- **Traditional SOC Challenges:** SOC teams often deal with too many alerts, disconnected security tools, manual investigation processes, and a shortage of skilled analysts. This can slow down investigations and lead to alert fatigue.
- **SOAR:** A platform that connects different security tools, such as SIEM, EDR, firewalls, and threat intelligence platforms, through a single interface. It also helps manage incidents using tickets and cases.
- **Orchestration:** Connecting different security tools so they can work together as part of one investigation workflow.
- **Automation:** Allowing predefined tasks to run automatically instead of requiring an analyst to perform every step manually.
- **Response:** Taking action based on an investigation, such as blocking a malicious IP, disabling a compromised account, or creating an incident ticket.
- **Playbooks:** Predefined workflows that guide how a particular alert or incident should be handled. They can include automated steps as well as decisions that require an analyst.
- **Phishing Playbook:** A workflow that helps investigate suspicious emails by checking for URLs and attachments and deciding what action should follow.
- **CVE Patching Playbook:** A workflow that helps track newly disclosed vulnerabilities, check affected assets, create patching tickets, and verify whether the patch has resolved the issue.
- **Human Involvement:** SOAR can handle repetitive tasks, but analysts are still needed for manual investigation, verification, and important decisions.

## Commands/Tools Used

### Threat Intelligence Workflow Practical

- Worked through an interactive threat intelligence integration workflow.
- Decided which parts of the workflow should be handled manually and which could be automated.
- Used the RUN option to execute the workflow and check the configuration.

## What I Learned

I learned that a traditional SOC depends on several different tools to investigate and respond to security alerts. Switching between these tools and performing the same tasks manually can take a lot of time, especially when the team is dealing with a large number of alerts.

SOAR helps by bringing these tools together and allowing them to work through predefined workflows called playbooks. I understood the difference between orchestration and automation: orchestration connects the tools, while automation allows the defined tasks to run without requiring an analyst to perform each step.

The phishing and CVE patching examples helped me understand how playbooks can be used in different situations. Instead of starting every investigation from scratch, analysts can follow an established process with specific actions and decision points.

The threat intelligence practical gave me an opportunity to work with a workflow and decide which steps should be manual and which could be automated.

One important thing I understood is that SOAR does not replace SOC analysts. Automation can save time on repetitive tasks, but analysts are still needed to investigate unusual situations, verify findings, and make decisions when the situation requires human judgement.

Overall, I got a basic understanding of how SOAR makes SOC workflows more organised and reduces the amount of repetitive work involved in security investigations.
