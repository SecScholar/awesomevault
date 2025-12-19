When we encrypt data on the web or on the internet, we use often use asymmetric encryption methods that involve sending user public keys to provide confidentiality and trust.

*Public Key Infrastructure (PKI) is the framework that helps to establish trust in the use of public key cryptography to sign and encrypt messages via digital certificates. A digital certificate is a public assertion of identity validated by a certificate authority (CA).*

1. Key Generation
2. Key Establishment
3. Key Storage
4. Key Usage
5. Key Archival
6. Key Destruction

Since these are publicly used, we need to protect them.

Public Key Infrastructure is an environment for where public encryption keys can be created and managed.

Certificate authorities or CA are responsible for issuing, validating, and revoking certificates.

## Certificate Authorities
PKIs, relying on CAs to validate organizations and create a web of trust across the internet, allows us to perform transactions confidently with websites.

PKIs require several elements to be effective. 
1. Reputable Certificate Authority that can issue certificates to orgs that want to communicate securely over the web. CAs operate in a hierarchy of certificates:
	1. Root CA: Self-Signed, validation CA for intermediate CAs
	2. Intermediate CA: Set of CAs responsible for handing out a Certificate Authority

### Certificate Process
To obtain a certificate, an org requires sending in a certificate signing request or a CSR, to a CA. This requires four to five key components.

1. The CSR should contain the orgs correct Public Key, Domain Name, and Digital Signature.

2. The CSR also must have the FQDN set for the organizations common name. For example: www. website .com 

3. Organizations can also provide a SAN or a subject alternative name, this allows for one certificate to apply for multiple subdomains attached to the FQDN.

4. Once the CA receives the CSR from the ORG, then it issues the certificate to the requesting organization.

### Registration Authorities
Registration Authorities are:
- Third parties that validate certificate authority
- Certified by Root CAs
- Only issues specified certificates.
*No matter who issues the certificates, each one has specific attributes for specific purposes.*

### Certificate Attributes
Certificates Authorities are required to maintain a database that contains info related to the certificates they've issued.

These can include:
- Serial Number
- Signature algorithm
- Public Key
- Expiration Date
**Defined in X.509 standard**

*These attributes are used to aid with certificate revocation from expiration or invalidation.*

### Certificate Revocation
A certificate can be revoked if:
- An organization using the certificate no longer exists
- Is a compromised or private key
- Fake certificate
### Certificate Revocation List
If a certificate is revoked or invalidated, it should be added to the CRL or the certificate revocation list. 
This is a type of blacklist, CAs maintain that must be updated frequently.

The X.509 standard also uses the OCSP or the Online Certificate Status Protocol, which is used to determine a certificates state. This works by having your client browser send a status request to an OCSP responded and receives a response as to whether a certificate is valid or has been revoked.

The OCSP helps by:
- Providing timely info on a certs status
- better bandwidth management since the client don't need to download a crl
- A grace period for expired certificates
*If we follow the guidelines set in the X.509 standard, we can be assured that internet certificates are valid and have been checked appropriately by reputable Certificate Authorities.*
