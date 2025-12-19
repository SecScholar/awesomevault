---
author: HackTheBoxAcademy
---
There are many different scenarios we could consider for illustrating the value of WHOIS data and use cases of lookups.
## Phishing Investigation
An email security gateway flags a suspicious email sent to multiple employees in a company. The email claims to be from the company's bank and urges recipients to click on a link to update their account information. A security analyst investigates the email and begins by performing a WHOIS lookup on the domain linked in the email
	The WHOIS record reveals the following:
		- **Registration Date**: The domain was registered a few days ago.
		- **Registrant**: The registrant's info is hidden behind a privacy service.
		- **Name Servers**: The name servers are associated with a known bulletproof hosting provider used for malicious activities.
	This combo of factors raises red flags for the analyst. The registration date, hidden registrant info, and suspicious hosting suggest a phishing campaign. The analyst alerts the company's IT department to block that domain and warns employees about the scam.
Further investigation into the hosting provider and associated IP addresses can also uncover additional phishing domains or infrastructure the threat actor uses.
