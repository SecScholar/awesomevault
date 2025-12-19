---
author: HackTheBoxAcademy
---
The **.well-known** standard which is defined in the [RFC 8615](https://datatracker.ietf.org/doc/html/rfc8615) serves as a standardized directory in a web apps root domain. 
	This directory usually is accessible via the **/.well-known/** path on the web server and it centralizes the metadata like configuration files and info related to its services, protocols, and security mechanisms.
	This directory simplifies searching for and accessing this info for various stakeholders such as web browsers, applications, and security tools. This enables clients to automatically locate and retrieve specific config files by constructing the proper URL
For example: `https://example.com/.well-known/security.txt`

The IANA maintains a [registry](https://www.iana.org/assignments/well-known-uris/well-known-uris.xhtml) of **.well-known** URIs, each of them serving a distinct purpose defined by specifications and standards.

| **URI Suffix**               | **Description**                                                                                       | **Status**  | **Reference**                                                                                                                |
| ---------------------------- | ----------------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| security.txt                 | Contains contact info for security researchers to report vulns.                                       | Permanent   | [RFC 9116](https://www.rfc-editor.org/rfc/rfc9116.html)                                                                      |
| /.well-known/change-password | Provides a standard URL for directing users to a password change page.                                | Provisional | [w3c_webappsec-change-password-url](https://w3c.github.io/webappsec-change-password-url/#the-change-password-well-known-uri) |
| openid-configuration         | Defines configuration details for OpenID Connect, an identity layer on top of the OAuth 2.0 protocol. | Permanent   | [openid](http://open.net/spec/openid-connect-discovery-1_0.html)                                                             |
| assetlink.json               | Used for verifying ownership of digital assets (e.g., apps) associated with a domain                  | Permanent   | [assetlinks](https://github.com/google/digitalassetlinks/blob/master/well-known/specification.md)                            |
| mta-sts.txt                  | Specifies the policy for SMTP MTA Strict Transport Security (MTA-STS to enhance email security.       | Permanent   | [RFC 8461](https://www.rfc-editor.org/info/rfc8461)                                                                          |
Each entry in the registry offers specific guidelines and requirements for implementation, ensuring a standardized approach to leveraging the **.well-known** mechanism for various applications.
## Web Recon and .well-known
Web reconnaissance and the **.well-known** URIs can be invaluable for discovering endpoints and config details that can be further tested in a pentest. One of these that is really useful is the **openid-configuration**
This is a part of the OpenID Connect Discovery protocol, which is an identity layer built on top of the OAuth 2.0 protocol. When a client application wants to use OpenID Connect for auth, it can retrieve the OpenID Connect Provider's config by accessing `https://example.com/.well-known/openid-configuration` endpoint. This endpoint returns a JSON document containing metadata about the provider's endpoints, support authentication methods, token issuance, and more:
```
{
  "issuer": "https://example.com",
  "authorization_endpoint": "https://example.com/oauth2/authorize",
  "token_endpoint": "https://example.com/oauth2/token",
  "userinfo_endpoint": "https://example.com/oauth2/userinfo",
  "jwks_uri": "https://example.com/oauth2/jwks",
  "response_types_supported": ["code", "token", "id_token"],
  "subject_types_supported": ["public"],
  "id_token_signing_alg_values_supported": ["RS256"],
  "scopes_supported": ["openid", "profile", "email"]
}

```

This info from openid-configuration provides multiple exploration opportunities. 
1. **Endpoint discovery**:
	   - Authorization Endpoint: Identify the URL for user authorization requests
	   - Token Endpoint: Finding the URL where tokens are issued.
	   - Userinfo Endpoint: Locating the endpoint that provides user information.
2. **JWKS URI**: The **jwks_uri** reveals the **JSON Web Key Set** (**JWKS**), detailing the cryptographic keys used by the server
3. **Supported Scopes and Response Types**: Understanding which scopes and response types are supported helps in mapping out the functionality and limitations of the OpenID Connect implementation.
4. **Algorithm Details**: Information about supported signing algorithms can be crucial for understanding the security measures in place.
Experimenting with the various **.well-known** URIs