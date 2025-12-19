# Group Policy Object (GPO) Facts

Group Policy is a fundamental feature of Microsoft Windows, particularly within Active Directory (AD) environments, enabling administrators to centrally manage and configure operating systems, applications, and user settings across an organization's network. This comprehensive system ensures consistency, enhances security, and streamlines the deployment and maintenance of IT infrastructure [^1].

## Core Functionality

*   **Centralized Management:** GPOs allow administrators to define and apply settings to multiple computers and users simultaneously from a central location, typically a Domain Controller [^1].
*   **Configuration Control:** They dictate how Windows looks, runs, and behaves, covering aspects from security protocols to user desktop environments [^1].
*   **Registry Modification:** GPOs primarily work by modifying registry settings on target computers and user profiles [^1].

## Types of Group Policy Settings

Group Policy settings are broadly categorized into two main sections:

*   **Computer Configuration:**
    *   **Description:** Applied to the computer itself, regardless of the logged-in user. Enforced when the computer boots up [^2].
    *   Crucial for managing the operating system's core services and security baseline [^2].
    *   Includes settings for software deployment, startup/shutdown scripts, password policies, network security, registry modifications (HKLM), system services, and User Rights Assignment [^2].
    *   **User Rights Assignment:** Defines specific actions users can perform on a computer (e.g., log on locally, shut down system) [^2].
*   **User Configuration:**
    *   **Description:** Applied to a specific user account and follows them across different machines. Enforced when a user logs in [^2].
    *   Customizes the user's experience and controls their access to resources and applications [^2].
    *   Includes settings for software assignment/publishing, logon/logoff scripts, browser configurations, registry modifications (HKCU), folder redirection, Control Panel settings, and Start Menu/Taskbar customization [^2].

## GPO Application Order (LSDOU)

GPOs are processed in a specific hierarchical sequence, with later policies potentially overwriting earlier ones. This order determines which settings take precedence when conflicts arise [^3]:

1.  **L**ocal Group Policy (on the computer itself).
2.  GPOs linked to the Active Directory **S**ite.
3.  GPOs linked to the Active Directory **D**omain.
4.  GPOs linked to **O**rganizational **U**nit(s) (applied from highest to lowest OU in the hierarchy) [^3].

This "last writer wins" principle ensures that more specific policies (e.g., OU-level) can refine or override broader policies (e.g., domain-level) [^3].

## Key Policy Types within GPOs

GPOs contain numerous settings categorized into important types:

*   **Account Policies:** Govern password requirements (complexity, length, history, expiration) and account lockout behavior (threshold, duration, reset counter) [^1].
*   **Local Policies/Audit Policy:** Tracks and logs specific security events (logons, account changes, file access) for monitoring and investigation [^1].
*   **Local Policies/User Rights Assignment:** Defines specific actions users can perform on a computer [^1].
*   **Local Policies/Security Options:** Controls various security behaviors like enforcing Ctrl+Alt+Delete before login or managing software installation [^1].
*   **Registry Policies:** Directly modify Windows Registry settings for fine-grained control [^1].
*   **File System Policies:** Set permissions and rules for files and folders across domain computers [^1].
*   **Software Restriction Policies (SRP) / AppLocker:** Control which applications are allowed to run, preventing unauthorized software [^1].
*   **Administrative Templates:** Provide a user-friendly interface for configuring OS and application settings without direct registry manipulation [^1].

## Summary

Group Policy Objects (GPOs) are essential for centralized management in Active Directory, enabling administrators to enforce consistent configurations, security settings, and user environments across an organization. Understanding their structure, application order, and the various policy types is crucial for effective network administration and security [^1].

#### Sources

[^1]: [[How to use Group Policies]]
[^2]: [[How to use Group Policies]]
[^3]: [[How to use Group Policies]]