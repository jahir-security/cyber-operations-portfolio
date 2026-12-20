# IR-002: Allowed Phishing Link - Fake Microsoft Login Page

## 1. Ticket Header

| Field | Value |
| :--- | :--- |
| **Report ID** | IR-002 |
| **Alert ID(s)** | N/A |
| **Platform / Lab** | TryHackMe SOC Simulator |
| **Date & Time** | 2026-12-19 01:58:17.822 |
| **Category / Severity** | Phishing / N/A |
| **Classification** | True Positive |
| **Escalated** | Yes |
| **Status** | Escalated |

## 2. Summary (5 Ws)
- **Who:** User `c.allen@thetrydaily.thm`.
- **What:** The user clicked a fake Microsoft login link (`hxxps://m1crosoftsupport[.]co/login`), and the firewall **allowed** the connection.
- **When:** `2026-12-19 01:58:17.822`.
- **Where:** Firewall/alert logs tied to `c.allen@thetrydaily.thm` and threat-intel check in `TryDetectThis`.
- **Why:** Fake login page using a misspelled domain (`1` instead of `i`, and `.co` instead of `.com`) to trick the user into entering their password.

## 3. What I Checked (Investigation Steps)
1. Reviewed the alert showing activity tied to `c.allen@thetrydaily.thm` at `2026-12-19 01:58:17.822` for `hxxps://m1crosoftsupport[.]co/login`.
2. Checked the URL in `TryDetectThis`, which confirmed it is malicious. Also noticed the fake spelling (`m1crosoftsupport[.]co` swaps `i` for `1` and uses `.co`).
3. Checked the firewall result and confirmed the user clicked the link and the firewall **allowed** the connection.
4. Classified the alert as a **True Positive** and selected **Escalation: Yes** because the page was reachable and credentials could have been entered.

   ![Incident report showing True Positive classification for c.allen@thetrydaily.thm](screenshots/report.png)

## 4. Indicators of Compromise (IOCs — Defanged)

| Type | Value | Note |
| :--- | :--- | :--- |
| Phishing URL | `hxxps://m1crosoftsupport[.]co/login` | Confirmed malicious in `TryDetectThis`; fake login page |
| Phishing Domain | `m1crosoftsupport[.]co` | Fake Microsoft spelling (`1` instead of `i`, `.co` TLD) |

*Affected internal user (not malicious): `c.allen@thetrydaily.thm`.*

## 5. Verdict & Next Steps
- **Verdict:** **True Positive — Escalation: Yes.** The URL is a confirmed malicious login page and the firewall allowed the connection, so it needs escalation in case the user typed in their password.
- **Recommended Actions:**
  - Contact `c.allen@thetrydaily.thm` (by phone or chat, not by replying to the suspicious email) to confirm whether they entered their password on the page.
  - Reset the user's password, log out all active sessions, and confirm MFA is enabled.
  - Check sign-in logs for any unusual logins or locations.
  - Run an antivirus/EDR scan on the user's computer.
  - Block `m1crosoftsupport[.]co` and `hxxps://m1crosoftsupport[.]co/login` on the firewall and email filter.
  - Search mail and firewall logs to see if any other users received the email or opened the link, and remove any copies from mailboxes.
  - Give the user a quick reminder on spotting fake domain spellings (`1` instead of `i`, `.co` instead of `.com`).
- **Lesson Learned:** Both cases today were phishing True Positives, but the firewall result decided the next step. A blocked link (`IR-001`) can be closed at L1, while an allowed fake login link (`IR-002`) has to be escalated right away because of possible password theft.
