# Enforce User Account Control (UAC)

User Account Control (UAC) is a critical security feature in Windows that helps prevent unauthorized changes to the operating system. By requiring explicit user consent or administrator credentials for actions that require elevated privileges, UAC significantly reduces the risk of malware and accidental misconfigurations compromising system security [^1].

## How UAC Works:

When a user attempts to perform an action that requires administrator privileges (e.g., installing software, changing system settings), UAC intervenes by presenting a prompt.

*   **Consent Prompt**: For users running as administrators, UAC displays a prompt asking for explicit permission to proceed. The desktop is dimmed (secure desktop) to prevent other applications from interfering [^1].
*   **Credential Prompt**: For standard users, UAC prompts for an administrator's username and password. This ensures that only authorized administrators can grant elevated privileges [^1].

## UAC Notification Levels and Security Implications:

UAC offers several levels of notification, which can be configured via Group Policy or the Local Security Policy editor (`secpol.msc`). The choice of level impacts the user experience and the security posture.

1.  **Always notify**:
    *   **Behavior**: Prompts for consent or credentials whenever an application attempts to run with administrator privileges or when system settings are changed. The desktop is dimmed (secure desktop) [^1].
    *   **Security**: Offers the **highest level of protection**. It requires explicit user interaction for all elevated actions and is highly resistant to overlay attacks because the secure desktop prevents malicious applications from simulating user input [^1].
2.  **Notify me only when apps try to make changes to my computer (default)**:
    *   **Behavior**: Prompts for consent for most administrative actions, and the desktop is dimmed. It does **not** prompt if the user is already running as an administrator and initiating the action themselves (this is known as "auto-elevate") [^1].
    *   **Security**: Provides a good balance between security and usability for administrators. It still offers strong protection against malware running with standard user privileges [^1].
3.  **Notify me only when apps try to make changes to my computer (do not dim my desktop)**:
    *   **Behavior**: Similar to the default setting, but the desktop is **not** dimmed [^1].
    *   **Security**: **Less secure**. This setting is more susceptible to "shatter" attacks or overlay attacks where a malicious application can trick the user into approving an action by drawing a fake prompt over the real one. **This setting is not recommended for production environments** [^1].
4.  **Never notify**:
    *   **Behavior**: UAC is effectively disabled. Applications run with the privileges they were launched with, and no prompts are shown [^1].
    *   **Security**: **Extremely insecure and strongly discouraged.** This setting bypasses a fundamental security control and should never be used in a production environment, as it allows any application to make system-level changes without user awareness or consent [^1].

## Enforcing UAC via Group Policy:

To ensure consistent and robust security across your domain, UAC settings should be enforced via Group Policy [^1].

**Navigation Path**:
`Computer Configuration` -> `Policies` -> `Windows Settings` -> `Security Settings` -> `Local Policies` -> `Security Options` [^1].

**Key UAC Policies to Configure**:

*   `User Account Control: Behavior of the elevation prompt for administrators in Admin Approval Mode`:
    *   **Options**: `Elevate without prompting`, `Prompt for consent`, `Prompt for credentials`.
    *   **Recommendation**: Set to `Prompt for consent` for standard administrative use, or `Prompt for credentials` for maximum security, forcing re-authentication even for administrators [^1].
*   `User Account Control: Run all administrators in Admin Approval Mode`:
    *   **Recommendation**: Set to `Enabled`. This ensures that even members of the Administrators group run with standard user privileges by default and must explicitly elevate for administrative tasks [^1].
*   `User Account Control: Detect application installations and prompt for elevation`:
    *   **Recommendation**: Set to `Enabled`. This helps detect programs that attempt to install themselves and prompt for elevation, adding a layer of protection against silent installations [^1].
*   `User Account Control: Only elevate executables that are signed and have a valid publisher`:
    *   **Recommendation**: Set to `Enabled`. This adds an extra layer of security by only allowing signed executables with a valid publisher to be elevated, reducing the risk of running unsigned or tampered code [^1].
*   `User Account Control: Virtualization enforced`:
    *   **Recommendation**: Typically `Enabled`. This relates to file and registry virtualization for backward compatibility [^1].
*   `User Account Control: Allow UIAccess applications to request elevation without using the secure desktop`:
    *   **Recommendation**: Set to `Disabled`. This setting is generally for specific UI automation scenarios and disabling it enhances security by ensuring all elevations use the secure desktop [^1].

By enforcing UAC through Group Policy, you establish a strong defense mechanism against malware, unauthorized changes, and accidental system misconfigurations, significantly improving the overall security posture of your Windows environment [^1].

#### Sources

[^1]: [[Enforce user account control]]