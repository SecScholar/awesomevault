# Configure Account Policies and User Account Control (UAC) Settings

Configuring robust account policies and effectively managing User Account Control (UAC) are critical layers of defense for securing user accounts and the overall Windows environment. These settings help enforce strong authentication practices and prevent unauthorized system modifications.

## Account Policies:

Account policies are managed centrally via Group Policy Objects (GPOs) and dictate the strength and lifecycle of user passwords, as well as account lockout behavior.

### 1. Password Policies:
These policies enforce the creation and management of strong passwords.

-   **Minimum password length**:
    -   **Description**: Sets the minimum number of characters a password must contain.
    -   **Recommendation**: A minimum of 12-15 characters is highly recommended for modern security. Shorter passwords are more susceptible to brute-force attacks.
-   **Password complexity requirements**:
    -   **Description**: Ensures passwords meet specific criteria, typically including a mix of uppercase letters, lowercase letters, numbers, and symbols.
    -   **Recommendation**: Always enable this policy. It significantly increases the difficulty of guessing or cracking passwords.
-   **Password history**:
    -   **Description**: Specifies how many unique passwords a user must use before they can reuse an old one.
    -   **Recommendation**: Set this to a value like 24 to prevent users from cycling back to easily remembered old passwords.
-   **Maximum password age**:
    -   **Description**: Dictates the maximum number of days a password is valid before the user is required to change it.
    -   **Recommendation**: A common range is 42-60 days. Shorter periods increase the frequency of password changes but can lead to users choosing weaker, more predictable passwords. Longer periods increase the risk if a password is compromised.
-   **Minimum password age**:
    -   **Description**: Sets the minimum number of days a password must be used before a user can change it.
    -   **Recommendation**: Typically set to 1 day to prevent users from immediately changing a newly assigned password to a known, weaker one.

### 2. Account Lockout Policies:
These policies protect against brute-force attacks by temporarily disabling an account after a certain number of failed login attempts.

-   **Account lockout threshold**:
    -   **Description**: The number of failed login attempts allowed before an account is locked.
    -   **Recommendation**: Set this to a low number (e.g., 5-10) to deter attackers. Too low a number can lead to legitimate users being locked out due to typos.
-   **Account lockout duration**:
    -   **Description**: How long an account remains locked.
    -   **Recommendation**: Set to a significant duration (e.g., 30 minutes to several hours) or set to '0' to require manual unlocking by an administrator, which adds an extra layer of scrutiny.
-   **Reset account lockout counter after**:
    -   **Description**: The time after which the failed login attempt counter is reset.
    -   **Recommendation**: A value of 15-30 minutes is common, allowing a user who made a few typos to attempt logging in again without being locked out.

**Implementation**: These policies are configured via Group Policy under:
`Computer Configuration` -> `Policies` -> `Windows Settings` -> `Security Settings` -> `Account Policies`.

## User Account Control (UAC):

UAC is a security feature that helps prevent unauthorized changes to Windows by requiring user consent or administrator credentials for actions that require elevated privileges.

### UAC Notification Levels and Security Implications:

UAC offers several levels of notification, configurable via Group Policy or the Local Security Policy editor (`secpol.msc`).

1.  **Always notify**:
    -   **Behavior**: Prompts for consent or credentials whenever an application attempts to run with administrator privileges or when system settings are changed. The desktop is dimmed (secure desktop).
    -   **Security**: Offers the highest level of protection. It's resistant to "shatter" attacks and overlay attacks because the secure desktop prevents malicious applications from simulating user input.
2.  **Notify me only when apps try to make changes to my computer (default)**:
    -   **Behavior**: Prompts for consent for most administrative actions, and the desktop is dimmed. It does not prompt if the user is already running as an administrator and initiating the action themselves (this is known as "auto-elevate").
    -   **Security**: Provides a good balance between security and usability for administrators.
3.  **Notify me only when apps try to make changes to my computer (do not dim my desktop)**:
    -   **Behavior**: Similar to the default, but the desktop is not dimmed.
    -   **Security**: **Less secure**. This setting is susceptible to "shatter" attacks or overlay attacks where a malicious application can trick the user into approving an action by drawing a fake prompt over the real one. **Not recommended.**
4.  **Never notify**:
    -   **Behavior**: UAC is effectively disabled. Applications run with the privileges they were launched with, and no prompts are shown.
    -   **Security**: **Extremely insecure and strongly discouraged.** This setting bypasses a fundamental security control and should never be used in a production environment.

### Enforcing UAC via Group Policy:

To ensure consistent security across your domain, UAC settings should be enforced via Group Policy.

**Navigation**:
`Computer Configuration` -> `Policies` -> `Windows Settings` -> `Security Settings` -> `Local Policies` -> `Security Options`.

**Key UAC Policies to Configure**:

-   `User Account Control: Behavior of the elevation prompt for administrators in Admin Approval Mode`:
    -   **Options**: `Elevate without prompting`, `Prompt for consent`, `Prompt for credentials`.
    -   **Recommendation**: `Prompt for consent` (for administrators) or `Prompt for credentials` (for maximum security, forcing re-authentication).
-   `User Account Control: Run all administrators in Admin Approval Mode`:
    -   **Recommendation**: `Enabled`. This ensures that even members of the Administrators group run with standard user privileges by default and must explicitly elevate.
-   `User Account Control: Detect application installations and prompt for elevation`:
    -   **Recommendation**: `Enabled`. Helps detect programs that try to install themselves and prompt for elevation.
-   `User Account Control: Only elevate executables that are signed and have a valid publisher`:
    -   **Recommendation**: `Enabled`. Adds an extra layer of security by only allowing signed executables to be elevated.
-   `User Account Control: Virtualization enforced`:
    -   **Recommendation**: Typically `Enabled`. This relates to file and registry virtualization for backward compatibility.
-   `User Account Control: Allow UIAccess applications to request elevation without using the secure desktop`:
    -   **Recommendation**: `Disabled`. This setting is generally for specific UI automation scenarios and disabling it enhances security by ensuring all elevations use the secure desktop.

By configuring these account policies and UAC settings, you significantly strengthen the security posture of your Windows environment.