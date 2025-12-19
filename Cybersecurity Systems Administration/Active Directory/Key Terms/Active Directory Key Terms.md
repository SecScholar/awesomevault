# Key Terms - Active Directory Folder

This note defines key terms related to Active Directory (AD), focusing on its core components, structure, and management.

## Definitions:

### Active Directory (AD)
-   **Definition**: A directory service developed by Microsoft for Windows domain networks. It is used for managing network resources, user accounts, security policies, and authentication within an organization [^1].
-   **Context**: Found in notes introducing Active Directory and its management.

### Domain
-   **Definition**: A logical grouping of computers and network resources that share a common directory database and security policies. In Active Directory, a domain is the fundamental administrative boundary [^2].
-   **Context**: Found in notes discussing joining networks and the structure of AD.

### Managing Active Directory Objects
-   **Definition**: The process of creating, modifying, deleting, and configuring various entities within Active Directory, such as user accounts, computer accounts, groups, organizational units (OUs), and group policy objects (GPOs) [^3].
-   **Context**: Found in notes detailing the administration of AD.

### Group Policies (GPOs)
-   **Definition**: A collection of settings that control the operational environment of user accounts, computer accounts, and the overall network. GPOs are used to enforce security settings, deploy software, and configure user environments [^4].
-   **Context**: Found in notes discussing the management and application of security settings and configurations.

### Hardening User Accounts
-   **Definition**: The overall process of implementing security measures to protect user accounts from compromise, including strong authentication, least privilege, and regular auditing [^5].
-   **Context**: Found in the main note for this folder, summarizing various security techniques.

### User Account Control (UAC)
-   **Definition**: A security feature in Windows that helps prevent unauthorized changes to the operating system by requiring user consent or administrator credentials for actions that require elevated privileges [^6].
-   **Context**: Found in notes related to user account security and Windows system hardening.

### Smart Card Authentication
-   **Definition**: A multi-factor authentication method that uses a physical smart card and a PIN to verify a user's identity, providing a higher level of security than password-based authentication [^7].
-   **Context**: Found in notes discussing advanced authentication methods for enhanced security.

### Organizational Unit (OU)
-   **Definition**: A container within an Active Directory domain used to organize objects such as users, groups, and computers. GPOs are typically linked to OUs to apply settings to specific objects [^8].
-   **Context**: Found in notes related to the structure and administration of Active Directory.

### Domain Controller (DC)
-   **Definition**: A server that hosts Active Directory Domain Services (AD DS) and manages authentication and authorization for the domain [^9].
-   **Context**: Found in notes explaining the core infrastructure of Active Directory.

### Lightweight Directory Access Protocol (LDAP)
-   **Definition**: A standard protocol used for accessing and managing directory information, forming the basis for many directory services, including Active Directory [^10].
-   **Context**: Found in notes related to directory service protocols and interoperability.

### Single Sign-On (SSO)
-   **Definition**: A feature that allows users to authenticate once with their network credentials and gain access to multiple network resources and applications without needing to log in again for each one [^1].
-   **Context**: Found in notes highlighting user convenience and productivity benefits of AD.

#### Sources

[^1]: [[Active Directory Introduction]]
[^2]: [[Managing Active Directory Objects]]
[^3]: [[Managing Active Directory Objects]]
[^4]: [[Group Policies Key Terms]]
[^5]: [[Hardening User Accounts]]
[^6]: [[Enforce user account control]]
[^7]: [[Configure smart card authentication]]
[^8]: [[Managing Active Directory Objects]]
[^9]: [[Active Directory Facts]]
[^10]: [[Active Directory Facts]]