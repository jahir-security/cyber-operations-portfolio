# OWASP Top 10 2025 - Insecure Data Handling - [12-03-2026]

## What This Covers

This room covers three OWASP Top 10 2025 categories related to how applications handle sensitive data, user input, and trusted software or data. The topics include Cryptographic Failures, Injection, and Software or Data Integrity Failures. The practical exercises demonstrate weaknesses involving encrypted data, server-side template injection, and insecure deserialization.

## Key Concepts

- **Cryptographic Failures (A04):** Occur when sensitive information is not properly protected. Common examples include storing passwords without secure hashing, using weak algorithms such as MD5, SHA-1, or DES, exposing encryption keys, and failing to encrypt data during transmission or storage.
- **Secure Cryptography:** Use established cryptographic libraries instead of creating custom encryption methods. Passwords should be protected using password-hashing algorithms such as bcrypt, scrypt, or Argon2. Encryption keys and credentials should be stored securely rather than hard-coded into source code or repositories.
- **Injection (A05):** Happens when an application handles user input unsafely and passes it to a system that interprets or executes it. Examples include SQL Injection, Command Injection, and Server-Side Template Injection (SSTI).
- **SQL Injection Prevention:** Use prepared statements and parameterised queries instead of directly combining user input with SQL queries.
- **Input Validation:** Treat user input as untrusted. Validate expected data types and formats, and use safe APIs rather than passing untrusted input directly to system commands.
- **Server-Side Template Injection (SSTI):** Occurs when user-controlled input is processed as template code by the server. This can allow an attacker to execute unintended template expressions and potentially access server-side information.
- **Software or Data Integrity Failures (A08):** Occur when applications trust software, updates, or data without checking their authenticity and integrity. Examples include unverified updates, untrusted scripts, and accepting modified files or data.
- **Integrity Verification:** Use cryptographic checks such as checksums to verify update packages and ensure that only trusted sources can modify important application files and build artefacts.
- **Insecure Deserialization:** Happens when an application processes untrusted serialized data without properly validating it. The practical demonstrated how a malicious Python pickle payload could be used to access a file on the server.

## Commands/Tools Used

### Practical Exercises

- **Cryptographic Failures:** Examined a note-sharing application that used a weak shared-derived key to protect notes. The task involved decrypting the notes to retrieve the hidden flag.
- **Injection:** Worked with a web application vulnerable to Server-Side Template Injection. The exercise involved using the template vulnerability to read `flag.txt` from the application's directory.
- **Software or Data Integrity Failures:** Worked with a Python deserialization practical involving a malicious serialized payload designed to read `flag.txt`.

No standalone command-line tools or commands were specified in the room material for these exercises.

## What I Learned

I learned that protecting sensitive data is not just about using encryption. The algorithms, key handling, and way encryption is implemented all matter. A weak or exposed key can make encrypted information accessible to an attacker.

The injection section helped me understand why applications should never blindly trust user input. If input is passed directly into a query, command, or template, it can be interpreted in an unintended way. The SSTI exercise demonstrated how a template-handling weakness could expose files on the server.

The deserialization exercise showed me another way an application can become vulnerable when it accepts data without properly checking it. A serialized object should not automatically be trusted just because it comes in an expected format.

Overall, I understood three important areas to check in an application: how sensitive information is protected, how user input is processed, and whether the application verifies the integrity and source of the data it uses.
