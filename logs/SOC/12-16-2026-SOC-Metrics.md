# SOC Metrics - [12-16-2026]

## What This Covers

This room focuses on how SOC team performance is measured using different metrics. It covers alert volume, False Positive Rate, Alert Escalation Rate, Threat Detection Rate, and response time metrics such as MTTD, MTTA, and MTTR. It also explains how these metrics help identify problems in SOC operations and what can be done to improve them.

## Key Concepts

- **Alerts Count (AC):** The total number of alerts received by the SOC team. It helps measure the workload of analysts. Too many alerts can overwhelm the team, while an unusually low number may indicate problems with SIEM or security monitoring.
- **False Positive Rate (FPR):** The percentage of alerts classified as False Positives out of all received alerts. A high FPR means analysts are dealing with too much unnecessary noise, making it easier to overlook real threats.
- **Alert Escalation Rate (AER):** The percentage of alerts escalated to L2 out of the total alerts. It helps evaluate how independently L1 analysts can investigate and handle alerts.
- **Threat Detection Rate (TDR):** The percentage of actual threats detected by the SOC team. A low detection rate means some threats are being missed, which can lead to serious security incidents.
- **Service Level Agreement (SLA):** An agreement between the SOC team and the organisation's management, or between an MSSP and its customers. It defines expectations for availability, detection, acknowledgement, and response times.
- **Mean Time to Detect (MTTD):** The average time between an attack taking place and its detection by SOC tools.
- **Mean Time to Acknowledge (MTTA):** The average time taken by an L1 analyst to start investigating a newly received alert.
- **Mean Time to Respond (MTTR):** The average time from when the SOC receives an alert until the breach is stopped. It includes the acknowledgement and response process.
- **Improving False Positive Rate:** Detection rules can be tuned to exclude trusted activities, and common alert triage tasks can be automated using SOAR or custom scripts.
- **Improving MTTD:** SOC engineers can improve detection rules and ensure SIEM logs are collected in real time without unnecessary delays.
- **Improving MTTA:** Analysts should receive real-time notifications, and alerts should be distributed properly among the analysts on shift.
- **Improving MTTR:** L1 analysts should escalate threats quickly to L2, and the team should have documented procedures for handling different attack scenarios.

## Commands/Tools Used

This room mainly focused on understanding SOC performance metrics and working with an interactive interface to manage them. It did not involve specific command-line tools.

### Practical Exercises

- **SOC Metrics Practice:** Worked through three different scenarios in the interactive interface by assigning suitable improvement tasks to address the reported SOC performance issues.

## What I Learned

This room helped me understand how SOC performance is measured and why simply receiving and investigating alerts is not enough. A SOC team also needs to make sure that threats are detected and handled within an acceptable time.

I learned about different metrics such as Alert Count, False Positive Rate, Alert Escalation Rate, and Threat Detection Rate. These metrics give an idea of how much work the team is handling, how many alerts are unnecessary, how often L1 needs senior support, and whether the SOC is successfully detecting threats.

The section on MTTD, MTTA, and MTTR helped me understand the different stages of handling an incident. MTTD measures how long it takes to detect an attack, MTTA measures how long an analyst takes to start investigating an alert, and MTTR measures how long it takes to stop the breach after the alert is received.

I also understood that a high False Positive Rate can create problems because analysts spend too much time investigating unnecessary alerts. Tuning detection rules and automating common tasks can help reduce this noise.

Another important point was that delays can happen at different stages. Detection rules or delayed SIEM logs can affect MTTD, poor notifications or uneven alert distribution can affect MTTA, and slow escalation or missing response procedures can increase MTTR.

In the practical section, I worked through three scenarios and assigned improvement tasks to address different SOC performance issues. This helped me understand how the metrics can be connected to actual problems in daily SOC operations.

Overall, this room helped me understand that SOC performance depends not only on detecting threats but also on reducing unnecessary alerts, acknowledging them quickly, and responding before the attackers achieve their goals.
