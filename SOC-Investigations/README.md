# IR-001: Blocked Phishing Link - Fake Amazon Delivery Email

## 1. Ticket Header

| Field | Value |
| :--- | :--- |
| **Report ID** | IR-001 |
| **Alert ID(s)** | 8815 (email alert; firewall alert ID: N/A) |
| **Platform / Lab** | TryHackMe SOC Simulator |
| **Date & Time** | 2026-12-19 01:54:51.679 (email alert) / 01:56:05.679 (outbound click) |
| **Category / Severity** | Phishing / Medium |
| **Classification** | True Positive |
| **Escalated** | No |
| **Status** | Closed |

## 2. Summary (5 Ws)
- **Who:** Recipient `h.harris@thetrydaily.thm` and internal endpoint `10.20.2.17`; sender `urgents@amazon[.]biz`.
- **What:** Inbound fake Amazon delivery email with a shortened external link (`hxxp://bit[.]ly/3sHkX3da12340`) and no attachment. An outbound attempt to open the link was blocked by the firewall.
- **When:** Email logged in Splunk at `2026-12-19 01:54:50.822`; Alert `8815` timestamped `2026-12-19 01:54:51.679` (queue time `01:56`); outbound click activity at `2026-12-19 01:56:05.679`.
- **Where:** Splunk 8.2.6 inbound email logs (`datasource: email`, `source: eventcollector`, `sourcetype: _json`) and firewall activity for `10.20.2.17`.
- **Why:** Fake package-delivery lure using a 48-hour deadline, a look-alike sender domain (`amazon[.]biz`), and a shortened link (`bit[.]ly`) to hide the real website.

## 3. What I Checked (Investigation Steps)
1. Opened Alert `8815` (`Inbound Email Containing Suspicious External Link`) in the TryHackMe SOC Simulator Alert queue. The alert description asked to check firewall or proxy logs to see whether any endpoint tried to open the URL and whether it was allowed or blocked.
2. Searched `urgents@amazon.biz` in Splunk 8.2.6, which returned 1 email event (`datasource: email`, `direction: inbound`, `attachment: None`). The message claimed an Amazon package could not be delivered within 48 hours and included `hxxp://bit[.]ly/3sHkX3da12340`.

   ![Splunk email log event for urgents@amazon.biz](screenshots/splunk-email-log.png)

3. Realized the email log only proves the email arrived—it does not show whether anyone clicked the link. Searched for `bit.ly/3sHkX3da12340` in Splunk (widening the time range beyond the 6-hour rolling window as needed) to find the matching outbound event from `10.20.2.17` at `01:56:05.679`.
4. Confirmed in the firewall log that the connection attempt was **blocked**.
5. Closed the alert as a **True Positive** with **No escalation** needed because the threat was stopped before connecting.

## 4. Indicators of Compromise (IOCs — Defanged)

| Type | Value | Note |
| :--- | :--- | :--- |
| Sender Email | `urgents@amazon[.]biz` | Look-alike sender pretending to be Amazon |
| Sender Domain | `amazon[.]biz` | Unofficial `.biz` domain |
| Phishing URL | `hxxp://bit[.]ly/3sHkX3da12340` | Shortened URL hiding the final destination |
| Email Subject | `Your Amazon Package Couldn't Be Delivered - Action Required` | Fake delivery notice with 48-hour urgency |

*Affected internal entity (not malicious): `h.harris@thetrydaily.thm` / `10.20.2.17`.*

## 5. Verdict & Next Steps
- **Verdict:** **True Positive — Escalation: No.** The email and link attempt were genuinely malicious, and the firewall blocked the connection before anything loaded.
- **Recommended Actions:**
  - Let `h.harris@thetrydaily.thm` know it was a phishing email and remind them to watch for fake domains (`.biz`), urgent deadlines, and shortened links.
  - Delete or quarantine the email from the mailbox and check if anyone else received it.
  - Keep `urgents@amazon[.]biz` and `hxxp://bit[.]ly/3sHkX3da12340` blocked on the email filter and firewall.
  - Keep an eye on `10.20.2.17` for any repeat attempts.
- **Lesson Learned:** At first I only searched the sender address and saw the email log, which made me stuck because I could not tell if the link was blocked or allowed. Searching the link itself (`bit.ly/3sHkX3da12340`) and checking the right time window showed the actual firewall result.
