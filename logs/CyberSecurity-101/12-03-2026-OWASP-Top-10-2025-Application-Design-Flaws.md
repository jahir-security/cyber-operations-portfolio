# OWASP Top 10 2025 - Application Design Flaws - [12-03-2026]

## What This Covers

This room introduces four OWASP Top 10 2025 categories related to weaknesses in application architecture, configuration, and development practices. The topics include Security Misconfigurations, Software Supply Chain Failures, Cryptographic Failures, and Insecure Design. Each topic includes examples of common weaknesses, prevention methods, and a practical challenge.

## Key Concepts

- **Security Misconfigurations (AS02):** Occur when applications, servers, or infrastructure are deployed with unsafe settings. Examples include default credentials, exposed services, publicly accessible cloud storage, unrestricted API access, and verbose error messages.
- **Preventing Misconfigurations:** Change default credentials, remove unnecessary services, restrict network exposure, apply least privilege, keep software updated, and regularly review cloud permissions and configurations.
- **Software Supply Chain Failures (AS03):** Occur when applications depend on compromised, outdated, or unverified third-party components. A vulnerable library or compromised software update can affect every application that depends on it.
- **SolarWinds Example:** The SolarWinds Orion compromise demonstrated how attackers could introduce malicious code into a trusted software update and affect organisations that installed it.
- **Supply Chain Security:** Verify third-party libraries and updates, monitor dependencies for vulnerabilities, secure CI/CD pipelines, and track the origin of software components.
- **Cryptographic Failures (AS04):** Happen when encryption is missing, weak, or implemented incorrectly. Common examples include hard-coded secrets, weak algorithms, poor key management, and invalid TLS certificates.
- **Cryptographic Protection:** Use established algorithms such as AES-GCM and ChaCha20-Poly1305, protect keys using dedicated key-management services, and maintain proper key and certificate inventories.
- **Insecure Design (AS06):** Occurs when security weaknesses are built into the application's architecture or business logic from the beginning. These problems cannot always be fixed by simply patching the code; the underlying design may need to change.
- **Threat Modelling:** Identify possible threats and abuse cases before implementation. Define security requirements and consider how users, APIs, and services could be misused.
- **AI-Related Design Risks:** Blindly trusting AI-generated code or model output can introduce weaknesses. Prompt injection, unverified models, excessive agent permissions, and missing human review can create additional security risks.
- **Secure Design Practices:** Apply least privilege, validate inputs and outputs, separate system prompts from user content, protect sensitive information, and require human review for high-risk AI actions.

## Commands/Tools Used

### Practical Exercises

- **Security Misconfigurations:** Examined a User Management API at port `5002` to identify information exposed through poorly configured API behaviour.
- **Software Supply Chain Failures:** Investigated an application at port `5003` that used an outdated `vulnerable_utils.py` component.
- **Cryptographic Failures:** Examined a web application at port `5004` and searched for the key needed to decrypt a protected file.
- **Insecure Design:** Tested an application at port `5005` to investigate whether its backend incorrectly assumed that only mobile devices would access it.

No specific command-line tools were required in the room material for these challenges.

## What I Learned

I learned that an application can become vulnerable even when its own code does not contain an obvious programming mistake. Incorrect server settings, exposed APIs, outdated dependencies, and poorly managed encryption keys can all create security problems.

The supply chain section helped me understand why third-party libraries and software updates also need to be checked. An application may depend on trusted components, but if one of those components is compromised, the application can be affected as well.

I also understood the difference between a cryptographic weakness and an insecure design problem. Cryptographic failures involve problems with protecting information, while insecure design comes from weaknesses in the way the application is planned and structured.

The practical challenges helped connect these concepts with real application behaviour. Overall, I learned that security needs to be considered during design, development, and deployment rather than added only after an application has been built.
