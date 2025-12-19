# Key Terms - Group Policies Folder

This note defines key terms related to Group Policies (GPOs) within Active Directory.

## Definitions:

### Group Policy Object (GPO)
-   **Definition**: A collection of settings that control the operational environment of user accounts, computer accounts, and the overall network. GPOs are used to enforce security settings, deploy software, and configure user environments [^1].
-   **Context**: Found in notes discussing the management and application of security settings and configurations.

### Organizational Unit (OU)
-   **Definition**: A container within an Active Directory domain used to organize objects suchs as users, groups, and computers. GPOs are typically linked to OUs to apply settings to specific objects [^2].
-   **Context**: Found in notes related to the structure and administration of Active Directory.

### Security Settings
-   **Definition**: Configurations that define the security posture of a system or network, including password policies, account lockout policies, audit policies, and user rights assignments. These are often managed via GPOs [^1].
-   **Context**: Found in notes discussing the implementation of security controls.

### Local Policies
-   **Definition**: Security settings that are applied directly to individual computers, rather than being enforced across an entire domain. However, GPOs can be used to manage local security policies on domain-joined machines [^1].
-   **Context**: Found in notes discussing security configurations at the machine level.

### Security Options
-   **Definition**: A category within Local Policies (and managed by GPOs) that contains numerous security-related settings, such as those for User Account Control (UAC), network security, and interactive logon behavior [^1].
-   **Context**: Found in notes detailing specific security configurations.

### Computer Configuration
-   **Definition**: A section in Group Policy that applies settings to the computer itself, regardless of which user logs in. These settings are typically applied during system startup [^3].
-   **Context**: Found in notes explaining the structure of GPOs.

### User Configuration
-   **Definition**: A section in Group Policy that applies settings to a specific user account. These settings are associated with the user's profile and follow them across different machines within the domain [^3].
-   **Context**: Found in notes explaining the structure of GPOs.

### Administrative Templates
-   **Definition**: A category within Group Policy providing a simplified interface for configuring OS and application settings without direct registry manipulation [^3].
-   **Context**: Found in notes detailing common GPO policy types.

#### Sources

[^1]: [[How to use Group Policies]]
[^2]: [[Managing Active Directory Objects]]
[^3]: [[How to use Group Policies]]