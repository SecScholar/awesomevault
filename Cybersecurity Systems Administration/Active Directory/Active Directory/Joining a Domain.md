![d_join_domain_secp8.mp4](asset://d_join_domain_secp8.mp4)
Here are your notes, organized for clarity and ease of reading, based on the video content you provided:

---

## **Guide: Joining a Windows Workstation to an Active Directory Domain**

This guide outlines the process of connecting a Windows workstation to an Active Directory domain, covering preparation, configuration, and the final login process.

---

### **1. Introduction: The Goal**

*   **Objective:** To join a Windows workstation to an Active Directory domain.
*   **Initial State:** The workstation is currently part of a default workgroup (e.g., "WorkGroup").
*   **Prerequisite:** An Active Directory domain must already be established. This involves:
    *   Installing a Windows Server system.
    *   Installing Active Directory Domain Services (AD DS).
    *   Configuring the server as a Domain Controller.
    *   Setting up the domain itself [^1].

---

### **2. Preparing the Domain Environment (Server-Side)**

*   **Demonstration Server Setup:**
    *   A Windows Server system is already configured.
    *   **Key Roles Installed:**
        *   Active Directory Domain Services (AD DS).
        *   DNS (Domain Name System).
    *   **Domain Controller:** The server acts as the domain controller for the domain named **`CorpNet.xyz`**.
*   **Crucial Component: DNS Server**
    *   The server is also functioning as the **DNS server** for the `CorpNet.xyz` domain.
    *   **Server IP Address:** `10.10.10.5`
    *   **Note:** In large-scale environments, DNS is often hosted on a separate server. For this demonstration, it's consolidated for convenience.
*   **Next Step:** Return to the workstation to configure it to join the `CorpNet.xyz` domain.

---

### **3. Configuring DNS Server Address on the Workstation**

*   **Problem:** The workstation needs to know how to contact the domain controller. It's not currently configured to use the Active Directory DNS server.
*   **Solution:** Manually configure the workstation's network settings to point to the domain's DNS server [^1].
*   **Steps:**
    1.  **Access Network Settings:**
        *   Right-click the **Network icon** in the notification area.
        *   Select **"Network and Internet settings"**.
        *   Click on **"Ethernet"** (or your active network connection).
    2.  **Edit IP Settings:**
        *   Scroll down to **"IP assignment"** and click **"Edit"**.
        *   Change the setting from **"Automatic (DHCP)"** to **"Manual"**.
        *   Turn **"IPv4"** **"On"**.
    3.  **Configure Static IP (Optional but Recommended for Demo):**
        *   **IP Address:** `10.10.10.199` (chosen to avoid DHCP conflicts).
        *   **Subnet Mask:** `255.255.255.0`.
        *   **Gateway:** `10.10.10.1` (router IP).
    4.  **Configure DNS Server:**
        *   **Preferred DNS:** `10.10.10.5` (the IP address of the Active Directory server/DNS server) [^1].
    5.  **Save Changes:** Click **"Save"**.
*   **Verification:**
    *   Open **Command Prompt** (as administrator).
    *   Run `ipconfig /all`.
    *   Confirm that the DNS server is listed as `10.10.10.5`.
*   **Outcome:** The workstation can now communicate with the domain controller.

---

### **4. Joining the Domain**

*   **Access System Properties:**
    *   Navigate back to the **System Properties** window (e.g., via Start > Right-click > System > Change).
    *   Click the **"Change"** button.
*   **Select Domain Membership:**
    *   Mark the **"Domain"** radio button.
    *   Enter the domain name: **`CorpNet.xyz`**.
    *   Click **"OK"**.
*   **Authentication:**
    *   You will be prompted for credentials.
    *   **Required:** An **administrative domain user account** (not a local administrator) [^1].
    *   **Username:** `dfellows` (example domain administrator).
    *   **Password:** Enter the password for the domain user account.
    *   Click **"OK"**.
*   **Confirmation:**
    *   A welcome message indicates successful authentication and domain join.
    *   Click **"OK"**.
*   **Restart Required:**
    *   The system must restart for the changes to take effect.
    *   Click **"OK"** and then **"Restart Now"**.

---

### **5. Logging In as a Domain User**

*   **Post-Reboot:** The system has restarted.
*   **Login Options:**
    *   You can still log in with the **local user account** that existed before joining the domain.
    *   A new option is available: **"Log in as Other user"**. This allows logging in with a **domain user account** [^1].
*   **Advantages of Domain Accounts:**
    *   **Single Identity:** Use one domain account to log into multiple workstations across the network.
    *   **Simplified Management:** Avoids creating and managing duplicate local user accounts with identical passwords on every machine [^1].
*   **How to Log In as a Domain User:**
    1.  **At the login screen:**
        *   Click **"Other user"**.
        *   **Method 1 (If domain is pre-selected):** Type the domain username (e.g., `dfellows`). The system will infer the domain.
        *   **Method 2 (Explicitly specify domain):** Type the domain name, followed by a backslash (`\`), then the username.
            *   Example: **`CorpNet\dfellows`**
            *   This explicitly tells the workstation which domain to look for the user account in.
    2.  **Enter Password:** Provide the password for the domain user account.
    3.  **Click "Sign in"**.
*   **First-Time Domain Login:**
    *   When logging in with a domain account for the first time on a workstation, the system needs to **provision the user profile**.
    *   This involves setting up the user's directory, installing default applications, and configuring the profile.
    *   This process may take a minute to complete.
*   **Outcome:** The domain user `dfellows` now has a profile and can access the workstation.

---

### **6. Summary**

*   The demonstration successfully illustrated the process of joining a Windows workstation to an Active Directory domain [^1].

---
#### Sources

[^1]: [[Joining a Domain]]