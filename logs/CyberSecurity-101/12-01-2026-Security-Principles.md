# Security Principles - [12-01-2026]

## What This Covers

This room introduces the basic principles used to understand and improve information security. It covers the CIA triad, DAD triad, security models, Defence-in-Depth, Zero Trust, Trust but Verify, ISO/IEC 19249, and the difference between vulnerabilities, threats, and risks. It also introduces the Shared Responsibility Model used in cloud services.

## Key Concepts

- **CIA Triad:** The three main security objectives:
  - Confidentiality – Ensures that information is accessible only to authorised people.
  - Integrity – Ensures that information remains accurate and that unauthorised changes can be detected.
  - Availability – Ensures that systems and information are accessible when required.
- **Authenticity:** Ensures that information or a document comes from the source it claims to come from.
- **Nonrepudiation:** Provides evidence that a person or entity performed an action or sent particular information, making it difficult for them to deny it later.
- **Parkerian Hexad:** Extends the traditional security discussion to six elements: Confidentiality, Integrity, Availability, Authenticity, Utility, and Possession.
  - Utility – Information must be in a usable form. Encrypted data without the required decryption key may still exist but cannot be used.
  - Possession – Protects information from being taken, copied, or controlled by unauthorised parties.
- **DAD Triad:** Represents the opposite of the CIA triad:
  - Disclosure – Opposite of confidentiality.
  - Alteration – Opposite of integrity.
  - Destruction/Denial – Opposite of availability.
- **Bell-LaPadula Model:** Focuses on confidentiality.
  - No Read Up – A user cannot read information at a higher security level.
  - No Write Down – A user cannot write information to a lower security level.
  - Its simplified rule is "write up, read down."
- **Biba Model:** Focuses on integrity.
  - No Read Down – A higher-integrity subject should not read from a lower-integrity object.
  - No Write Up – A lower-integrity subject should not write to a higher-integrity object.
  - Its simplified rule is "read up, write down."
- **Clark-Wilson Model:** Focuses on maintaining data integrity through controlled procedures.
  - Constrained Data Items (CDIs) – Data whose integrity must be protected.
  - Unconstrained Data Items (UDIs) – Data that has not yet been validated.
  - Transformation Procedures (TPs) – Approved operations that modify protected data.
  - Integrity Verification Procedures (IVPs) – Procedures that check the validity of protected data.
- **Defence-in-Depth:** Uses multiple layers of security controls instead of depending on a single security mechanism. If one layer fails, other layers can still provide protection.
- **ISO/IEC 19249 Architectural Principles:**
  - Domain Separation – Separates components into different security domains.
  - Layering – Organises systems into layers so that security controls can be applied at different levels.
  - Encapsulation – Hides internal implementation and allows access through defined interfaces.
  - Redundancy – Uses additional components or resources to improve availability and integrity.
  - Virtualization – Allows multiple isolated environments to share physical hardware.
- **ISO/IEC 19249 Design Principles:**
  - Least Privilege – Gives users only the permissions required for their tasks.
  - Attack Surface Minimisation – Reduces unnecessary services, features, and entry points.
  - Centralized Parameter Validation – Validates input through a common mechanism.
  - Centralized General Security Services – Uses centralised services for security functions such as authentication.
  - Preparing for Error and Exception Handling – Designs systems to handle failures safely without exposing sensitive information.
- **Trust but Verify:** Allows trust but requires checking and monitoring activity through logs and security mechanisms.
- **Zero Trust:** Does not automatically trust a user or device based on its location or ownership. Access must be authenticated and authorised before resources are reached.
- **Microsegmentation:** Divides a network into small segments and restricts communication between them. This helps limit the damage if one device or segment is compromised.
- **Vulnerability:** A weakness in a system that could be exploited.
- **Threat:** A potential danger that could exploit a vulnerability.
- **Risk:** The likelihood of a threat exploiting a vulnerability combined with the potential impact on the organisation.
- **Shared Responsibility Model:** Explains how security responsibilities are divided between a cloud provider and its customer.
  - IaaS – The provider manages physical infrastructure and virtualisation, while the customer manages the operating system, applications, and data.
  - PaaS – The provider also manages the operating system and runtime, while the customer remains responsible for application code, configuration, and data.
  - SaaS – The provider manages the application and underlying infrastructure, while the customer remains responsible for accounts, access settings, and their data.

## Commands/Tools Used

This room mainly focused on security concepts, models, and practical knowledge checks. It did not require specific command-line tools.

### Practical Learning

- Compared confidentiality, integrity, and availability using everyday examples involving online shopping and patient records.
- Examined how disclosure, alteration, and destruction or denial affect information systems.
- Reviewed the rules of the Bell-LaPadula, Biba, and Clark-Wilson security models.
- Applied the ISO/IEC 19249 design principles to different security scenarios.
- Compared Trust but Verify with Zero Trust using a scenario involving a contractor's laptop accessing an office network.
- Identified vulnerabilities, threats, and risks in a scenario involving an outdated web server and a customer database.
- Compared security responsibilities across IaaS, PaaS, and SaaS cloud services.

## What I Learned

I learned that security is not just about preventing unauthorised access. A secure system also needs to protect the accuracy of its information and keep services available when people need them. The CIA triad helped me understand these three basic objectives, while the DAD triad showed what can happen when they fail.

The security models helped me understand that confidentiality and integrity are not exactly the same thing. Bell-LaPadula focuses on preventing information from being disclosed to lower security levels, while Biba focuses on protecting the integrity of information. Clark-Wilson adds the idea of using approved procedures and verification checks when handling important data.

I also understood why relying on a single security control is not enough. Defence-in-Depth uses multiple layers, while Zero Trust requires access to be verified instead of automatically trusting devices connected to an internal network. Microsegmentation helps restrict communication and contain the impact of a compromise.

The ISO/IEC 19249 principles gave me a better idea of how security can be considered during system design. Least privilege, reducing the attack surface, centralised validation, and safe error handling are practical principles that can help reduce weaknesses.

Finally, I learned to distinguish a vulnerability from a threat and a risk. An outdated server may contain a vulnerability, attackers looking for that weakness represent the threat, and the likelihood and impact of a successful attack determine the risk. The Shared Responsibility Model also helped me understand that cloud security responsibilities change depending on whether the service is IaaS, PaaS, or SaaS.

Overall, this room gave me a foundation for understanding how security principles guide the design, protection, and operation of systems.
