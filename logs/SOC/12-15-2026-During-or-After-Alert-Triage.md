# During or After Alert Triage - [12-15-2026]

## What This Covers

This room focuses on what happens after an L1 analyst investigates an alert. It covers three important parts of SOC work: alert reporting, escalation, and communication. It explains when an alert should be passed to an L2 analyst, what information should be included in an alert report, and how to communicate when something needs further attention.

## Key Concepts

- **Alert Reporting:** Writing down the important details and findings from an alert investigation before closing it or passing it to another analyst. This helps the next analyst understand what happened without starting the investigation from scratch.
- **Alert Escalation:** Passing a suspicious or complex alert to an L2 analyst when it needs deeper investigation or additional action.
- **Communication:** Sometimes an investigation requires information from other departments, such as IT or HR. Analysts may need to contact them to confirm certain activities or get more details.
- **Five Ws:** A useful approach for writing alert reports:
  - **Who:** Which user was involved?
  - **What:** What action or activity took place?
  - **When:** When did the suspicious activity start and end?
  - **Where:** Which device, IP address, or website was involved?
  - **Why:** Why was the activity considered suspicious, and what was the reason for the final verdict?
- **When to Escalate:** Alerts involving major cyberattacks, required remediation, communication with external parties, or situations that an L1 analyst cannot fully understand should be escalated to L2.
- **Escalation Process:** The alert is investigated, a report is written, and a verdict is assigned. If further investigation is required, the alert is assigned to the L2 analyst on shift.
- **L2 Investigation:** After receiving the alert, L2 reviews the report, investigates further, validates the activity, and coordinates with other departments when necessary.
- **Requesting Senior Support:** If something about an alert is unclear, an L1 analyst should ask for help instead of closing an alert without properly understanding it.

## Commands/Tools Used

This room mainly focused on alert reporting, escalation, and communication through the SOC dashboard. It did not involve specific command-line tools.

### Practical Exercises

- **SOC Dashboard:** Worked with the SOC dashboard to review alerts and understand the reporting and escalation workflow.
- **Alert Reporting:** Opened the phishing alert, reviewed its details, and used the Five Ws approach to write an analyst comment.
- **Alert Escalation:** Worked through the escalation process by assigning alerts to the L2 analyst and providing an intermediate verdict.
- **Alert Investigation:** Investigated another alert and added a detailed comment before following the escalation workflow.

## What I Learned

This room helped me understand what happens after an L1 analyst finishes the initial alert investigation. Simply marking an alert as True Positive or False Positive is not always enough. Sometimes the findings need to be properly documented or passed to someone with more experience.

I learned how important alert reporting is, especially when an alert needs to be escalated. Using the Five Ws makes it easier to organise the information and explain what happened, who was involved, and why the activity was considered suspicious.

I also understood when an alert should be escalated to L2. If an incident requires deeper investigation, remediation, or actions beyond the responsibility of L1, it should be passed to the appropriate analyst. The report also helps L2 understand the initial investigation instead of starting everything from the beginning.

The communication section covered some situations that can happen during real SOC work. For example, if L2 does not respond to a critical alert, the analyst should follow the emergency contact procedure. If an account is compromised, the affected user should be contacted through an alternative method instead of the compromised communication platform.

Another important point was that if I realise I have misclassified an alert, I should immediately inform L2 rather than ignore it. Similarly, if SIEM logs are not working properly, the issue should be reported instead of skipping the investigation.

Overall, this room helped me understand that an L1 analyst's job is not just about identifying suspicious activity. Proper reporting, knowing when to escalate, and communicating with the right people are also important parts of SOC operations.
