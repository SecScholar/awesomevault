# Restrict Local Accounts on Domain-Joined Machines

Restricting the use and management of local accounts on domain-joined computers is a critical security measure. While domain accounts are the primary means of authentication and management, local accounts, if not properly controlled, can become significant security vulnerabilities, enabling privilege escalation and bypassing domain security policies [^1].

## Risks Associated with Unrestricted Local Accounts:

*   **Privilege Escalation**: Compromised local administrator credentials grant an attacker full control over the specific machine, allowing them to install malware, disable security software, or pivot to other systems [^1].
*   **Credential Reuse and Weak Passwords**: Without centralized management, local administrator passwords are often weak, reused across multiple machines, or left at default values, making them easy targets [^1].
*   **Inconsistent Security Posture**: Different local configurations and passwords across machines make centralized security management and auditing difficult [^1].
*   **Bypassing Domain Policies**: Local accounts are not directly governed by domain password policies or lockout policies, potentially allowing for insecure configurations [^1].

## Strategies for Restricting and Managing Local Accounts:

### 1. Prioritize Domain Account Administration:
*   **Best Practice**: For day-to-day administration and user access on domain-joined machines, always use domain accounts [^1].
*   **Group Policy**: Use Group Policy to grant necessary administrative rights to specific domain security groups (e.g., "IT Administrators"). This ensures that administrative access is centrally managed and audited [^1].

### 2. Implement Centralized Local Administrator Password Management:
*   **Local Administrator Password Solution (LAPS)**: This Microsoft-provided solution is the industry standard for managing local administrator accounts [^2].
    *   **How it Works**: LAPS deploys a client agent to each computer and a management tool for administrators. It assigns a unique, randomized, and complex password to the local administrator account on each machine. These passwords are then stored securely in Active Directory attributes, accessible only to authorized personnel [^2].
    *   **Benefits**:
        *   **Eliminates Password Reuse**: Each machine has a unique password.
        *   **Strong Passwords**: Generates complex, long passwords.
        *   **Controlled Access**: Administrators can retrieve passwords for specific machines via AD or PowerShell.
        *   **Automated Rotation**: Passwords can be automatically rotated on a schedule.
    *   **Implementation**: Requires deploying the LAPS client (MSI) to all workstations and servers, and the LAPS UI/PowerShell module to administrator workstations. Configuration involves creating a new AD attribute and setting permissions.
*   **Manual Rotation (Less Secure Alternative)**: If LAPS is not feasible, establish a strict policy for manually changing local administrator passwords regularly (e.g., quarterly) and ensuring they are strong, unique, and documented securely. This is significantly more labor-intensive and prone to error [^1].

### 3. Limit Local Account Creation and Usage:
*   **Group Policy**: Use Group Policy to prevent standard users from creating new local accounts or to restrict the ability to manage local groups [^1].
    *   **User Rights Assignment**: Policies like `Deny log on locally` or `Deny log on as a service` can be used to restrict which accounts can log on to specific machines [^1].

### 4. Restrict Access to Local Security Policy and User Management Tools:
*   **Group Policy**: Prevent standard users from accessing sensitive administrative tools [^1].
    *   **User Rights Assignment**: Deny users the right to `Access this computer from the network` or `Log on locally` if they are not administrators [^1].
    *   **Control Panel/MMC Access**: Use policies to prevent access to `secpol.msc` (Local Security Policy), `lusrmgr.msc` (Local Users and Groups), and other administrative consoles [^1].

### 5. Secure Built-in Local Accounts:
*   **Administrator Account**:
    *   **Rename**: Change the default "Administrator" name to something less obvious [^3].
    *   **Disable**: If not strictly required for recovery, disable the built-in local administrator account [^3].
    *   **LAPS Integration**: LAPS manages the password for the *current* local administrator account, regardless of its name [^2].
*   **Guest Account**:
    *   **Disable**: The local Guest account should always be disabled [^3].

By implementing these strategies, organizations can significantly reduce the attack surface associated with local accounts, ensuring that administrative access is controlled, auditable, and secure [^1].

#### Sources

[^1]: [[Restrict local accounts]]
[^2]: [[Use password managers]]
[^3]: [[Secure default accounts]]