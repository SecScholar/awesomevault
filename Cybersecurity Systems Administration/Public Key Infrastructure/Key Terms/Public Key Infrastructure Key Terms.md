# Key Terms - Public Key Infrastructure Folder

This note defines key terms related to Public Key Infrastructure (PKI).

## Definitions:

### Public Key Infrastructure (PKI)
-   **Definition**: A system of hardware, software, policies, and procedures needed to create, manage, distribute, use, store, and revoke digital certificates and manage public-key encryption. It is fundamental for secure communication and authentication.
-   **Context**: Found in notes related to encryption, digital certificates, and secure communication protocols.

### Certificate Authority (CA)
-   **Definition**: A trusted entity that issues digital certificates. CAs verify the identity of entities (individuals, organizations, servers) and bind them to public keys via digital certificates.
-   **Context**: Found in notes discussing the components of PKI.

### Digital Certificate
-   **Definition**: An electronic document that uses a digital signature to bind a public key with an identity. It is used to verify the identity of the certificate owner and to enable secure communication.
-   **Context**: Found in notes related to encryption and authentication.

### Certificate Template
-   **Definition**: A pre-defined set of settings used by a Certificate Authority to issue certificates. Templates specify properties such as the certificate's purpose, validity period, key usage, and security settings.
-   **Context**: Found in notes related to configuring certificate issuance.

### Enterprise Root CA
-   **Definition**: The top-level Certificate Authority in an organization's private PKI hierarchy. It is responsible for issuing certificates to subordinate CAs and is typically self-signed.
-   **Context**: Found in notes discussing PKI hierarchy and setup.

### Enterprise Issuing CA
-   **Definition**: A Certificate Authority within an organization's PKI that is subordinate to the Enterprise Root CA. It is responsible for issuing certificates directly to end-users, computers, or services.
-   **Context**: Found in notes discussing PKI hierarchy and setup.