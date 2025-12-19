This guide covers the fundamental tasks of managing Active Directory objects using the **Active Directory Users and Computers** utility on a Windows Server.

---

### **1. Introduction & Environment**

*   **Purpose:** Demonstration of managing Active Directory objects.
*   **Environment:**
    *   Performed from a **Windows Server system** (named **DC1**).
    *   **Server Manager** utility is used.
    *   Server has **Active Directory Domain Services role** installed, making it a domain controller.
    *   Hosting the **CorpNet.xyz** domain.

---

### **2. Accessing Active Directory Users and Computers**

*   **Navigation:**
    1.  Open **Server Manager**.
    2.  Click **Tools**.
    3.  Click **Active Directory Users and Computers**.
*   **Note:** This utility can also be installed and run from a **workstation** (e.g., using Windows Admin Center), but for this demo, it's run directly from the server.

---

### **3. Understanding the Active Directory Users and Computers Utility**

*   **Initial View:**
    *   **Left Pane:** Displays the domain name (**CorpNet.xyz**) and its expandable structure.
    *   **Right Pane:** Shows the objects contained within the selected item in the left pane.
*   **Container Objects:**
    *   **Definition:** Objects designed to hold and organize other Active Directory objects.
    *   **Purpose:** To keep the domain tidy and prevent a single, messy list of all objects.
    *   **Default Containers (created automatically):**
        *   Built-in
        *   Computers
        *   ForeignSecurityPrinciples
        *   ManagedServiceAccounts
        *   Users
    *   These are basic and primarily hold default AD objects.

---

### **4. Organizational Units (OUs)**

*   **Definition:** A special type of container object offering more flexibility and functionality than basic containers [^1].
*   **Purpose:** To organize objects within the domain, allowing for more granular control and structure [^1].
*   **Common Organizational Approaches:**
    *   **By Division/Department:** (Example used in demo)
        *   `Domain Controllers` (Default OU)
        *   `MarketingUsers`
        *   `ResearchUsers`
        *   `SalesUsers`
        *   `TestUsers`
    *   **By Geography:** (e.g., North America, Europe, Asia)
*   **Benefits:**
    *   Allows administrators to mirror the organizational structure [^1].
    *   Facilitates easier management and application of policies [^1].
*   **Example:** Expanding `ResearchUsers` OU shows user accounts for that department.

---

### **5. Creating Organizational Units (OUs)**

*   **Steps:**
    1.  In **Active Directory Users and Computers**, select your domain (e.g., `CorpNet.xyz`).
    2.  Click the **"Create a new organizational unit in this domain"** button.
    3.  Enter the **Name** for the new OU (e.g., `Technical Support`).
    4.  **Crucial Option:** Check **"Protect container from accidental deletion"**. This is highly recommended to prevent accidental deletion of the OU and all its contents [^1].
    5.  Click **OK**.
*   **Hierarchical Structure:** OUs can contain other OUs, creating a tree-like structure [^1].
    *   **Example:** Creating `Help Desk` and `Backline Support` OUs *within* the `Technical Support` OU.

---

### **6. Creating User Accounts**

*   **Purpose:** User accounts are the most common objects within OUs. They allow users to:
    *   **Authenticate** to the domain.
    *   **Log on** to domain-joined workstations.
    *   **Control access** to domain resources [^1].
*   **Steps (within a selected OU, e.g., `Help Desk`):**
    1.  Click the **"Create a new user in the current container"** icon.
    2.  **User Information:**
        *   Enter **First name** and **Last name**.
        *   Provide a **User logon name** (often dictated by organizational policy, e.g., `first initial + last name`).
    3.  **Password Settings:**
        *   Enter an initial **Password**.
        *   **Recommended:** Check **"User must change password at next logon"** for security [^1].
        *   Other options: `User cannot change password`, `Password never expires`, `Account is disabled`.
    4.  Click **Next**, then **Finish**.
*   **Demo Examples:**
    *   Roger Meinert (`rmeinert`)
    *   Tom Czachor (`tczachor`)
    *   Dustin Johnson (`djohnson`)

---

### **7. Creating Group Accounts**

*   **Purpose:** Groups simplify resource management. Instead of assigning permissions to individual users, you assign them to a group, and then add users to that group [^1].
*   **Steps (within a selected OU, e.g., `Help Desk`):**
    1.  Click the **"Create a new group in the current container"** icon.
    2.  Enter a **Group name** (e.g., `Midnight Shift`).
    3.  Click **OK**.
*   **Adding Members to a Group:**
    1.  **Double-click** the created group (e.g., `Midnight Shift`).
    2.  Go to the **Members** tab.
    3.  Click **Add**.
    4.  Enter the **names of the users** to add (e.g., Roger, Tom, Dustin).
    5.  Click **OK** after each user or after entering multiple names.
    6.  Click **OK** to close the group properties.
*   **Benefit:** All users in the `Midnight Shift` group can be granted the same resource access permissions efficiently, rather than configuring each user individually [^1].

---

### **8. Summary**

*   The demonstration covered the management of Active Directory objects, with a focus on **User Objects** and **Group Objects**, utilizing **Organizational Units** for effective organization [^1].

---
#### Sources

[^1]: [[Managing Active Directory Objects]]