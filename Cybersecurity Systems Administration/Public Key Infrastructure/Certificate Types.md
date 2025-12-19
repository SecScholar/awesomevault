Depending on the purpose, there are different types of certificates that are used to verify organizations identity, and ownership of the public key.


## Root Certificates
- First certificate a CA creates
- Self-signed
- Used to sign other certificates
- Different approval processes depending on the certificate and the organization.
## Subject Alternative Name (SAN) Certificates
Allow for covering multiple domains with one certificate
## Wildcard Certificates
Is a certificate that can cover any subdomain related to its fqdn like so * .example.com
## Code-Signing Certificates
- Used by app developers
- Proves app legitimacy
- No certificate causes warning
## Self-Signed Certificates
- Not validated by a CA
- Easy and free to make
- No protection or security
- Users see a warning when visiting a site
## Email Certificates
- S/MIME Protocol
- Contains public keys
- Internal CAs

## User and Computer Certificates
You can also use certificates to identify and validate individuals users and computers performing tasks over a secure network.

## Websites that use SSL/TLS
These certificates validates that the website is authentic and secure.
When a site wants to purchase a certificate, there are three validation levels a CA can offer.
- Domain validation
- Organization validation
- Extended validation

| **Domain Validation**                            | **Organization Validation**                            | **Extended Validation**                              |
| ------------------------------------------------ | ------------------------------------------------------ | ---------------------------------------------------- |
| Not very secure                                  | Domain validation level and prove organization is real | Highest level of trust                               |
| Issued to anyone listed as admin on WHOIS record | Each CA has their own protocol                         | Domain-level and in-depth validation of organization |
| Validated only with email or phone call          | May take 1-3 days to be issued                         | May take 1-5 days to be issued                       |
| Issues within minutes                            |                                                        |                                                      |
