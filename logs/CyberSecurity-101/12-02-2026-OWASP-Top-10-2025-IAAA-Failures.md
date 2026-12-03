# OWASP Top 10 2025 - IAAA Failures - [12-02-2026]

## What This Covers

This room introduces IAAA, which stands for Identity, Authentication, Authorisation, and Accountability. It explains how weaknesses in these areas can affect web application security. The three OWASP Top 10 2025 categories covered are Broken Access Control, Authentication Failures, and Logging & Alerting Failures.

## Key Concepts

- **Identity:** The unique account or identifier representing a user or service, such as a username, email address, or user ID.
- **Authentication:** The process of verifying that an identity belongs to the person or service claiming it. Passwords, OTPs, and passkeys are common authentication methods.
- **Authorisation:** Determines what an authenticated user is allowed to access or perform.
- **Accountability:** Records and monitors user activities so that it is possible to determine who performed an action, when it happened, and where it originated.
- **Broken Access Control (A01):** Occurs when an application does not properly enforce access permissions on every request.
- **IDOR (Insecure Direct Object Reference):** A common access-control weakness where changing an object identifier, such as an account ID in a URL, allows access to another user's information.
- **Horizontal Privilege Escalation:** Accessing another user's data or resources while remaining at the same privilege level.
- **Vertical Privilege Escalation:** Gaining access to functions or resources belonging to a higher privilege level, such as administrator access.
- **Authentication Failures (A07):** Occur when an application cannot reliably verify a user's identity. Examples include username enumeration, weak passwords, missing rate limits, login logic flaws, and insecure session handling.
- **Account Registration and Username Handling:** Applications should handle usernames consistently and enforce uniqueness using their canonical form to prevent account-confusion issues.
- **Session Security:** Sessions should be rotated when important account changes occur, such as password changes or privilege updates.
- **Logging & Alerting Failures (A09):** Occur when security-relevant activities are not properly recorded or monitored. Missing login events, unclear error logs, insufficient log retention, and lack of alerts make investigations difficult.
- **Security Logging:** Important events include failed and successful logins, password and MFA changes, role changes, and administrative actions.
- **Monitoring and Alerting:** Repeated login failures, unusual access patterns, and unexpected privilege changes should be monitored. Logs should be centralised and protected from unauthorised modification.

## Commands/Tools Used

### Practical Exercises

- **Broken Access Control:** Examined a web application's account ID in the URL and changed the identifier to check whether another user's account information could be accessed.
- **Authentication Failures:** Tested the registration and login flow by registering a username with different letter casing from the existing administrator username.
- **Logging & Alerting Failures:** Investigated application logs to identify the source IP of a brute-force attempt, the account that was accessed, and the endpoint the attacker attempted to use.

No command-line tools were required for these browser-based practical exercises.

## What I Learned

I learned that identifying a user, verifying their identity, deciding what they can access, and recording their actions are four different responsibilities. All four need to work correctly for an application to be secure.

The access-control exercise helped me understand how changing an account ID in a URL can expose another user's information when the server does not properly check permissions. This is a horizontal privilege escalation because the attacker accesses another user's data without gaining a higher role.

The authentication exercise showed how inconsistent username handling can create problems in the registration and login process. Authentication is not just about checking a password; the application must also handle identities and sessions correctly.

The logging exercise helped me understand why logs are important during an investigation. Login attempts, account access, and requested endpoints can help reconstruct what an attacker did. If these events are missing or incomplete, it becomes much harder for a security team to understand an incident.

Overall, I learned that an application must verify identity, enforce permissions on the server, and maintain useful security logs. A weakness in any of these areas can allow unauthorised access or make an attack difficult to investigate.
