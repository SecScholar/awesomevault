# Configure User Account Restrictions

Restricting user accounts in Active Directory is a fundamental security practice that limits the potential attack surface and enforces the principle of least privilege. This involves configuring various settings that control when, where, and how users can access network resources [^1].

## Key Restrictions and Their Implementation:

### 1. Account Lockout Policies:
These policies help mitigate brute-force attacks by temporarily disabling an account after a specified number of failed login attempts [^2].

*   **Account lockout threshold**: The number of failed login attempts allowed before the account is locked.
    *   **Recommendation**: Set this to a low number, such as 5-10 attempts, to deter attackers without inconveniencing legitimate users too much.
*   **Account lockout duration**: The period for which an account remains locked.
    *   **Recommendation**: Set this to a significant duration (e.g., 30 minutes to several hours) or set it to '0' to require manual unlocking by an administrator, which adds an extra layer of scrutiny.
*   **Reset account lockout counter after**: The time after which the failed login attempt counter is reset.
    *   **Recommendation**: A value of 15-30 minutes is common, allowing a user who made a few typos to attempt logging in again without being locked out.

**Implementation**: These settings are configured via Group Policy under:
`Computer Configuration` -> `Policies` -> `Windows Settings` -> `Security Settings` -> `Account Policies` -> `Account Lockout Policy` [^2].

### 2. Account Expiration:
This feature allows administrators to set a specific date when a user account will automatically expire and become disabled. It's crucial for managing temporary accounts [^1].

*   **Use Case**: Ideal for contractors, interns, temporary employees, or trial accounts.
*   **Implementation**: Set via **Active Directory Users and Computers**:
    1.  Right-click the user account.
    2.  Select `Properties`.
    3.  Go to the `Account` tab.
    4.  Under `Account options`, check `Account is disabled` if needed, and under `Expires`, select `End of` and choose the expiration date [^1].

### 3. Disabling Accounts:
Manually disabling accounts is essential when a user leaves the organization, goes on extended leave, or when an account is no longer needed [^1].

*   **Best Practice**: Always disable accounts immediately upon an employee's departure to prevent unauthorized access. Do not delete them immediately, as they may be needed for auditing or data recovery purposes [^1].
*   **Implementation**: Via **Active Directory Users and Computers**:
    1.  Right-click the user account.
    2.  Select `Disable Account` [^1].

### 4. Logon Hours:
This restriction limits the times during which a user account can log on to the network [^1].

*   **Use Case**: Useful for service accounts or specific user roles that only require access during business hours.
*   **Implementation**: Via **Active Directory Users and Computers**:
    1.  Right-click the user account.
    2.  Select `Properties`.
    3.  Go to the `Account` tab.
    4.  Under `Logon Hours`, select the hours and days the account is permitted to log on. Unselected times indicate disallowed logon periods [^1].

### 5. Allowed Workstations (Logon To):
This feature allows administrators to specify which computers a user account is permitted to log on to [^1].

*   **Use Case**: Enhances security by ensuring that accounts can only be used from authorized workstations, reducing the risk of compromise if credentials are leaked.
*   **Implementation**: Via **Active Directory Users and Computers**:
    1.  Right-click the user account.
    2.  Select `Properties`.
    3.  Go to the `Account` tab.
    4.  Under `Logon To`, select `The following computers` and enter the computer names [^1].
    5.  Alternatively, `All computers` is the default.

## Additional Considerations:

*   **User Rights Assignment**: Beyond these direct account settings, User Rights Assignment policies (found in Group Policy under `Computer Configuration` -> `Policies` -> `Windows Settings` -> `Security Settings` -> `Local Policies` -> `User Rights Assignment`) can further restrict what users can do, such as preventing them from logging on locally to servers or shutting down the system [^1].
*   **Principle of Least Privilege**: Always aim to grant only the necessary permissions. Regularly review user rights and group memberships [^1].
*   **Auditing**: Ensure that account logon events (successes and failures) are audited to detect potential misuse or policy violations [^1].

#### Sources

[^1]: [[Configure user account restrictions]]
[^2]: [[Configure account password policies]]