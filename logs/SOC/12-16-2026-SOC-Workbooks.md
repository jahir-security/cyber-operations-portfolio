# SOC Workbooks - [12-16-2026]

## What This Covers

This room focuses on using SOC workbooks to make alert investigations easier and more consistent. It covers how identity and asset inventories help analysts gather information about users and systems, why network diagrams are useful during investigations, and how workbooks guide L1 analysts through the different steps of alert triage.

## Key Concepts

- **Identity Inventory:** A collection of information about employees and service accounts, including their usernames, email addresses, roles, and privileges. It helps analysts understand who is involved in an alert and whether their activity is expected.
- **Asset Inventory:** A list of an organisation's computing resources, such as servers and workstations. It provides details like hostname, location, IP address, operating system, and asset owner.
- **Sources of Identity Information:** Identity details can be collected from Active Directory, Entra ID, SSO providers, HR systems, or custom solutions such as CSV and Excel files.
- **Sources of Asset Information:** Asset details can be obtained from Active Directory, SIEM or EDR platforms, MDM solutions, and custom-maintained inventories.
- **Network Diagrams:** Visual representations of an organisation's network, including locations, subnets, and their connections. They help analysts understand where an IP address belongs and how different parts of the network communicate.
- **SOC Workbooks:** Also called playbooks, runbooks, or workflows. They provide structured steps for investigating and responding to specific types of alerts so that analysts follow a consistent process.
- **Enrichment:** Gathering additional information about a user, host, or IP address using resources such as Threat Intelligence, identity inventory, and asset inventory.
- **Investigation:** Using the collected information along with SIEM logs to understand the activity and decide whether it is legitimate or suspicious.
- **Escalation:** Passing an alert to L2 for further investigation or contacting the affected user when additional confirmation is required.
- **Workbook Structure:** The unusual login location workbook was divided into three main stages: Enrichment, Investigation, and Escalation.

## Commands/Tools Used

This room mainly focused on using inventory sources, network diagrams, and interactive SOC workbooks. It did not involve specific command-line tools.

### Practical Exercises

- **Identity and Asset Inventory:** Reviewed how identity and asset information can help provide context during alert investigations.
- **Network Diagram:** Worked through a scenario involving suspicious connections, VPN access, and scanning activity across different network subnets.
- **Workbook Building:** Used the interactive interface to practise building investigation workbooks by dragging and dropping the available steps into their correct positions.

## What I Learned

This room helped me understand why investigating an alert sometimes requires more information than what is available in SIEM logs. Knowing that a user logged into a server or accessed a file does not always tell us whether the activity is suspicious. We also need to understand who the user is, what their role is, and whether they should have access to that system or information.

I learned about identity and asset inventories and how they help provide this additional context. Identity inventory gives information about employees and service accounts, while asset inventory provides details about servers and workstations. These details can come from different sources, such as Active Directory, SIEM, EDR, MDM, and HR systems.

The network diagram section helped me understand how important network structure is during an investigation. An IP address alone does not explain much unless we know which subnet it belongs to and what that part of the network is used for. The example involving VPN access and scanning across different subnets showed how a network diagram can help reconstruct suspicious network activity.

The most important part of this room was understanding SOC workbooks. Instead of investigating every alert from scratch, L1 analysts can follow predefined steps prepared by senior analysts. This helps avoid missing important details and keeps investigations consistent.

I also learned the three main stages of a workbook: Enrichment, Investigation, and Escalation. First, we gather information about the affected user or system. Then we investigate the activity using the available information and SIEM logs. Finally, depending on the findings, we either escalate the alert to L2 or communicate with the affected user when necessary.

In the practical section, I worked with an interactive interface to arrange the steps and build different investigation workbooks. This helped me understand how an investigation can be divided into smaller steps instead of treating the entire process as one large task.

Overall, this room helped me understand how identity information, asset inventory, network diagrams, and SOC workbooks work together to make alert triage more organised and consistent.
