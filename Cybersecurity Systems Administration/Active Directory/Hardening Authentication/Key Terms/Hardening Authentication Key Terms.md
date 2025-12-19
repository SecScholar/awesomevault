# Key Terms - Hardening Authentication Folder

This note defines key terms related to hardening authentication mechanisms within Active Directory.

## Definitions:

### Authentication
-   **Definition**: The process of verifying the identity of a user, process, or device, typically as a prerequisite to granting access to information or resources [^1].
-   **Context**: Found in notes related to security and access control.

### Hardening
-   **Definition**: The process of securing a system by reducing its surface of vulnerability and denying or protecting potential attack vectors. In the context of authentication, it means making the authentication mechanisms more robust and resistant to attacks [^2].
-   **Context**: Found in notes related to security best practices for systems and accounts.

### Multi-Factor Authentication (MFA)
-   **Definition**: An authentication method that requires the user to provide two or more verification factors to gain access to a resource. This typically includes something the user knows (password), something the user has (a token or smart card), and/or something the user is (biometrics) [^3].
-   **Context**: Found in notes discussing advanced security measures for authentication.

### Smart Card Authentication
-   **Definition**: A specific type of MFA that uses a physical smart card and a PIN to verify a user's identity, offering strong resistance to phishing and credential theft [^4].
-   **Context**: Found in notes detailing methods for secure user authentication.

### Password Policies
-   **Definition**: Rules enforced by Active Directory that dictate password complexity, length, history, and expiration, aimed at preventing weak or compromised passwords [^5].
-   **Context**: Found in notes on securing user accounts and authentication mechanisms.

### Account Lockout Policies
-   **Definition**: Security settings that temporarily disable an account after a specified number of failed login attempts, mitigating brute-force attacks [^5].
-   **Context**: Found in notes related to account security and preventing unauthorized access.

### Service Accounts
-   **Definition**: Special accounts used by applications or services to run under a specific security context, often requiring careful management to prevent compromise [^6].
-   **Context**: Found in notes discussing the security of non-user accounts.

### Managed Service Accounts (MSA/gMSA)
-   **Definition**: Enhanced service accounts in Active Directory that automate password management, improving security and reducing administrative overhead [^6].
-   **Context**: Found in notes on modern security practices for service accounts.

#### Sources

[^1]: [[Hardening Authentication Key Terms]]
[^2]: [[Hardening Authentication Key Terms]]
[^3]: [[Configure smart card authentication]]
[^4]: [[Configure smart card authentication]]
[^5]: [[Configure account password policies]]
[^6]: [[Secure default accounts]]