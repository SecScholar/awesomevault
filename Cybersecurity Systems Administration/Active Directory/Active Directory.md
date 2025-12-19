# Active Directory (AD)

Active Directory (AD) is Microsoft’s proprietary directory service for Windows domain networks, providing centralized management of users, computers, groups, and network resources. It serves as the backbone for modern Windows-based networks, enabling unified administration, authentication, authorization, and policy enforcement across an enterprise [^1].

## 1. Introduction to Active Directory

AD offers several key benefits for network management and security:

*   **Centralized Management and Control** 🏢: Administrators can manage all network resources (file servers, printers, applications, workstations) from a single console. Permissions, access rights, and configurations are enforced consistently across the network, reducing misconfigurations and streamlining operations [^1].
*   **Security Administration**: AD is paramount for implementing and enforcing security policies, including password complexity, account lockout, and auditing settings. It facilitates granular access controls, ensuring users have only necessary permissions [^1].
*   **Single Sign-On (SSO)** 🔑: Users authenticate once with their network credentials to access multiple network resources and applications without repeated logins [^1].
*   **Simplified Resource Location and Access** 📍: AD allows publishing network resources (shared folders, printers), making them discoverable and accessible via a centralized search function, while ensuring secure access based on user permissions [^1].

## 2. Core Components and Functions

AD is built upon several key components:

*   **Active Directory Domain Services (AD DS)**: The core service storing and managing directory data, handling authentication, authorization, and queries. It stores objects like users, groups, and computers [^2].
*   **Domain Controller (DC)**: A server hosting AD DS, responsible for authentication, authorization, and replicating directory data. Each DC contains a writable copy of the AD database [^2].
*   **Lightweight Directory Services (AD LDS)**: A lightweight version of AD DS for applications needing directory services without full AD DS features [^2].
*   **Federation Services (AD FS)**: Enables SSO across organizational boundaries using standards like SAML and OAuth [^2].
*   **Rights Management Services (AD RMS)**: Protects sensitive information by enforcing usage policies (e.g., encryption, access restrictions) [^2].
*   **Certificate Services (AD CS)**: Issues and manages digital certificates for secure communications and authentication [^2].

## 3. Logical Structure

AD organizes network resources hierarchically:

*   **Forest**: The top-level container, containing one or more domains. It shares a common schema, configuration, and global catalog, acting as the security boundary [^2].
*   **Tree**: A collection of related domains with a contiguous DNS namespace (e.g., `company.com`, `sales.company.com`). Domains in a tree share a common schema and configuration [^2].
*   **Domain**: A logical grouping of objects (users, computers, groups) sharing a common directory database and policies, identified by a DNS name (e.g., `CorpNet.xyz`). It's the fundamental administrative unit [^1, ^2].
*   **Organizational Unit (OU)**: A container within a domain used to organize objects (users, computers, groups, other OUs) for easier management, delegation of control, and application of Group Policies [^1, ^2].

## 4. Physical Components

*   **Domain Controllers (DCs)**: Servers hosting AD DS, containing replicated copies of the AD database for redundancy and availability [^2].
*   **Global Catalog**: A distributed repository with partial copies of all objects in the forest, enabling fast searches across domains [^2].
*   **Schema**: Defines the types of objects and attributes that can be stored in AD [^2].
*   **Sites**: Physical groupings of DCs for efficient replication and authentication [^2].

## 5. Key Features

*   **Group Policy**: Centralized management of user and computer settings, enforcing security policies, software deployment, and configurations [^1].
*   **LDAP (Lightweight Directory Access Protocol)**: The standard protocol for accessing and managing directory information [^1].
*   **Trust Relationships**: Domains in a forest have automatic two-way, transitive trusts, allowing users in one domain to access resources in another [^2].
*   **Replication**: Directory data is replicated across DCs for redundancy and availability [^2].

## 6. Security

*   **Delegation**: Assigning administrative tasks to specific users or groups [^1].
*   **Access Control Lists (ACLs)**: Defining permissions for objects [^1].
*   **Auditing**: Tracking changes and access to directory objects [^1].

## 7. Use Cases

*   Centralized user management [^1].
*   Secure resource access [^1].
*   Policy enforcement [^1].
*   Single sign-on (SSO) [^1].
*   Compliance and auditing [^1].

## 8. Best Practices

*   Regularly back up AD data [^2].
*   Secure domain controllers [^2].
*   Use strong password policies [^1].
*   Monitor and audit AD activity [^2].
*   Plan and document AD structure [^2].

#### Sources

[^1]: [[Active Directory Introduction]]
[^2]: [[Active Directory Facts]]