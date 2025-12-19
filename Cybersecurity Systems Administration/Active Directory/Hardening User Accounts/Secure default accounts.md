# Secure Default and Built-in Accounts

Default and built-in accounts in Active Directory and Windows operating systems are often prime targets for attackers due to their well-known names and the potential for weak or default credentials. Proactively securing these accounts is a critical step in hardening your environment [^1].

## Key Default Accounts and Their Security Measures:

### 1. Active Directory Domain Built-in Accounts:

*   **Administrator Account**:
    *   **Description**: The primary administrative account for the domain, possessing the highest level of privileges [^2].
    *   **Security Best Practices**:
        *   **Rename the Account**: Change the default "Administrator" name to a unique, non-obvious identifier. This can be achieved via Group Policy: `Computer Configuration` -> `Policies` -> `Windows Settings` -> `Security Settings` -> `Local Policies` -> `Security Options` -> `Accounts: Rename administrator account` [^3].
        *   **Disable the Account**: If not actively used for specific recovery scenarios or administrative tasks, disable the domain Administrator account. This prevents its direct use [^3].
        *   **Assign a Strong, Unique Password**: If the account must remain enabled, assign an extremely strong, complex, and unique password that is changed regularly [^3].
        *   **Limit Usage**: Avoid using this account for daily administrative tasks. Instead, create dedicated administrative accounts with specific, limited privileges (following the principle of least privilege) [^3].
        *   **Auditing**: Ensure all activities performed by this account are logged and audited [^3].

*   **Guest Account**:
    *   **Description**: Designed for temporary access without requiring a password. It has very limited privileges [^3].
    *   **Security Best Practices**:
        *   **Disable the Account**: This is the most critical step. The Guest account should almost never be enabled in a production environment, as it provides an easy, anonymous entry point. This can be configured via Group Policy: `Computer Configuration` -> `Policies` -> `Windows Settings` -> `Security Settings` -> `Local Policies` -> `Security Options` -> `Accounts: Guest account status` [^3].

### 2. Local Machine Built-in Accounts (on Domain-Joined Machines):

*   **Administrator (Local)**:
    *   **Description**: The built-in administrator account on individual Windows machines [^3].
    *   **Security Best Practices**:
        *   **Implement Local Administrator Password Solution (LAPS)**: This is the most effective method. LAPS assigns unique, randomized, and regularly rotated passwords to the local administrator account on each machine, storing them securely in Active Directory. This prevents password reuse and provides controlled access [^4].
        *   **Rename or Disable**: If LAPS is not implemented, consider renaming the local administrator account and/or disabling it. Rely on domain administrator accounts for management [^3].
        *   **Assign Strong, Unique Passwords**: If enabled and not managed by LAPS, ensure it has a strong, unique password that is changed regularly and securely documented [^3].

*   **Guest (Local)**:
    *   **Description**: The built-in guest account on individual Windows machines [^3].
    *   **Security Best Practices**:
        *   **Disable the Account**: Ensure the local Guest account is disabled on all machines [^3].

### 3. Service Accounts:
*   **Description**: While not strictly "default" accounts, service accounts (e.g., `svc_sql`, `svc_web`, `svc_apppool`) are often created with predictable names and can be targets if not secured properly [^5].
*   **Security Best Practices**:
    *   **Use Unique, Strong Passwords**: Assign complex, randomly generated passwords [^5].
    *   **Grant Least Privilege**: Ensure service accounts only have the minimum permissions required for the service to function. Avoid granting administrative rights unless absolutely necessary [^5].
    *   **Utilize Managed Service Accounts (gMSA/MSA)**: For domain-joined services, Managed Service Accounts (MSAs) and Group Managed Service Accounts (gMSAs) offer automated password management, eliminating the need for manual rotation and reducing the risk of compromised credentials. gMSAs are preferred for services running on multiple servers [^5].

By diligently securing these default and built-in accounts, you close common entry points for attackers and significantly improve the overall security posture of your Active Directory environment [^3].

#### Sources

[^1]: [[Secure default accounts]]
[^2]: [[Active Directory Facts]]
[^3]: [[Secure default accounts]]
[^4]: [[Restrict local accounts]]
[^5]: [[Secure default accounts]]