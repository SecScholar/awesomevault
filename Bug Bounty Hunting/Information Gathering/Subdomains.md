---
author: HackTheBoxAcademy
---
Beneath the surface level of any domain, regardless of all that is found in digging through DNS records, lies the potential network of subdomains. 

Subdomains are extensions of the main domain, often created to organize and separate different sections or functionalities of a website.
A company may use `blog.example.com` for its blog, `shop.example.com` for it's eCommerce web app, or `mail.example.com` for it's email services.

# Reasons why it matters for web recon
Subdomains are know to host a lot of valuable info and resources that aren't directly linked from the main website. This means:
- **Development and Staging Environments**: Companies often will test new features or updates for deploying them to the main site. Due to relaxed security measures, these environments sometimes will have vulnerabilities or expose information that is sensitive to the organization.
- **Hidden Login Portals**: Self explanatory, hidden login portals means they are likely used for administration and not meant to be publicly accessible. Attackers seeking unauthorized access can find these as attractive targets.
- **Legacy Applications**: Older applications left behind sometimes are on the subdomains, potentially containing outdated software with known vulnerabilities.
- **Sensitive Information**: Subdomains can inadvertently expose confidential documents, internal data, or configurations files that are valuable to attackers.
## Subdomain Enumeration
`Subdomain Enumeration` is a form of reconnaissance that systematically identifies and lists subdomains connected to the domain. Subdomains are typically represented by A or AAAA records by DNS. Furthermore, CNAME records might be used to create aliases for subdomains, pointing them to other domains or subdomains.

There are two ways to enumerate subdomains:
	1. **Active Subdomain Enumeration**: This means directly interacting with the target domains DNS servers to uncover subdomains. One way to do this is by `DNS Zone Transfer`, where a misconfigured server may reveal a complete list of subdomains. However, due to tightened security measures, this normally cannot be done.
		One method more commonly used is to brute force enumerate, by testing a list of potential subdomain names against the target domain. Tools like dnsenum, ffuf, and gobuster automate this process, using word lists of common subdomain names or custom generated lists based on specific patterns.
	2. **Passive Subdomain Enumeration**:  This relies on external sources of info to discover subdomains without directly querying the target's DNS servers. One valuable resource is **Certificate Transparency (CT) logs**, public repos of SSL/TLS certificates. These certs often include a list of associated subdomains in their subject alternative name field, providing a treasure trove of potential targets.
		This can also be done by using search engines like google or duck duck go. By employing specialized dorks (e.g, site:), you can filter results to show only subdomains related to the target domain.
		Various databases and tools also aggregate DNS data from multiple sources, allowing you to search for subdomains without interacting with the target.
Various databases and tools aggregate DNS data from multiple sources, allowing you to search for subdomains without directly interacting with the target.

Active enumeration offers more control and potential for comprehensive discovery but can be more detectable.
Passive enumeration is stealthier but may not uncover all existing subdomains. 
Combining both approaches provides a thorough and effective solution to subdomain enumeration.

### Subdomain Brute-Force Enumeration
Although a noisy method for subdomain enumeration, brute-forcing is a powerful technique that leverages per-defined lists of potential subdomain names. It's very easy and simple to do and it will systematically test the names in the list against the target domain. By using crafted word-lists, you can significantly increase the efficiency and effectiveness of your subdomain discovery efforts.

To start, i'll break it down into 4 steps:
1. **Word-list Selection**: The process begins with selecting a word-list containing potential subdomain names. These word-lists can be:
	1. **General Purpose**: Containing a broad list of common subdomain names (e.g., **dev**, **staging**, **blog**, **mail**, **admin**, **test**). This approach is useful when you don't know the targets naming conventions.
	2. **Targeted**: Focuses on specific industries, technologies, or naming patterns relevant to the target. This approach is more efficient and reduces the chances of false positives.
	3. **Custom**: You can create your own word-list based on specific keywords, patterns, or intel gathered from other sources.
2. **Iterating and Querying**: A script or tool iterates through the word-list, appending each word or phrase to the main domain (e.g., example.com) to create potential subdomain names (e.g., **dev.example.com, **staging.example.com).
3. **DNS Lookup**: A DNS query is performed for each potential subdomain to check if it resolves to an IP address. This is typically done using the A or AAAA record type. 
4. **Filtering and Validation**: If a subdomain resolves successfully, it's added to list of valid subdomains. Further validation steps might be taken to confirm the subdomain's existence and functionality (e.g., by attempting to access it through a web browser).

| **Tool**      | **Description**                                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `dnsenum`     | Comprehensive DNS enumeration tool that supports dictionary and brute-force attacks for discovering subdomains.                 |
| `fierce`      | User-friendly tool for recursive subdomain discovery, featuring wildcard detection and an easy to use interface.                |
| `dnsrecon`    | Versatile tool that combines multiple DNS reconnaissance techniques and offers customizable output formats.                     |
| `amass`       | Actively maintained tool focused on subdomain discovery, known for its integration with other tools and extensive data sources. |
| `assetfinder` | Simple yet effective tool for finding subdomains using various techniques, ideal for quick and lightweight scans.               |
| `puredns`     | Powerful and flexible DNS brute-forcing tool, capable of resolving and filtering results effectively.                           |
## DNSEnum
`dnsenum` is a versatile and widely-used command-line tool written in Perl. It's a comprehensive toolkit for DNS reconnaissance, providing various functionalities to gather information about a target domain's DNS infrastructure and potential subdomains. This tool offers key functions such as:
- **DNS Record Enumeration**: `dnsenum` can retrieve various DNS records, including A, AAAA, NS, MX, and TXT records, providing a comprehensive overview of the target's DNS configuration.
- **Zone Transfer Attempts**: The tool automatically attempts zone transfers from discovered name servers. While most servers are configured to prevent unauthorized zone transfers, a successful attempt can reveal a treasure trove of DNS information.
- **Subdomain Brute-forcing**: `dnsenum` supports brute-force enumeration of subdomains using a word-list and this involves systematically testing potential subdomain names against the target domain to identify valid ones.
- **Google Scraping**: The tool can scrape Google search results to find additional subdomains that might not be listed in DNS records directly.
- **Reverse Lookup**: `dnsenum` can perform reverse DNS lookups to identify domains associated with a given IP address, potentially revealing other websites hosted on the same server.
- **WHOIS Look-ups**: The tool can also perform WHOIS queries to gather information about domain ownership and registration details.
For example, if we wanted to use `dnsenum` to enumerate subdomains on `inlanefreight.com`, we would do so by using a list like the popular `subdomains-top1million-20000.txt` word-list from **SecLists**, which contains the top 20000 most common subdomains.
```
bash
dnsenum --enum inlanefreight.com -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt -r
```
In the command :
- `dnsenum --enum inlanefreight.com`: We specified the target domain we wanted to enumerate, along with a shortcut for some tuning options --enum.
- `-f /usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt`: We indicated the path to our SecLists file we chose for brute-forcing.
- `-r`: This option enables recursive subdomain brute-forcing, meaning that if `dnsenum` finds a subdomain, it will then try to enumerate subdomains of that subdomain.

# DNS Zone Transfers
Brute-forcing is really easy and can be resourceful, but there's a lot of noise that comes with using brute-forcing tools to uncover hidden material. 
There happens to be a much better route, this is called DNS Zone Transfers. DNS zone transfers are designed to replicate DNS records between name servers.

### What is a DNS Zone Transfer really?
A dns zone transfer is a wholesale copy of all DNS records within a zone (a domain and its subdomains) from one name server to another. This process is essential for maintaining consistency and redundancy across DNS servers. If it is not adequately secured, unauthorized parties can download the entire zone file, revealing a complete list of subdomains, their associated IP addresses and other sensitive data.
![[Pasted image 20251019131741.png]]
1. **Zone Transfer Request (AXFR)**: The secondary DNS server initiates the process by sending a zone transfer request to the primary server. 
	  *This request typically uses the AXFR (Full Zone Transfer) type.*
2. **SOA Record Transfer**: Upon receiving the request (and potentially authenticating the secondary server), the primary server responds by sending its Start of Authority (SOA) record. 
	  *The SOA record contains vital information about the zone, including its serial number, which helps the secondary server determine if its zone data is current.*
3. **DNS Records Transmission**: The primary server then transfers all the DNS records in the zone to the secondary server, one by one. 
     *This includes records like A, AAAA, MX, CNAME, NS, and others that define the domain's subdomains, mail servers, name servers, and other configurations.*
4. **Zone Transfer Complete**: Once all records have been transmitted, the primary server signals the end of the zone transfer. 
	  *This notification informs the secondary server that it has received a complete copy of the zone data.*
5. **Acknowledgement (ACK)**: The secondary server sends an acknowledge message to the primary server, confirming the successful receipt and processing of the zone data. 
     *This is the final zone transfer process.*
### The Zone Transfer Vulnerability

Zone transfers are essential for legitimate DNS management. However, a misconfigured DNS server can transform this process into a significant security vulnerability. The core issue is in the access control governing who can initiate a zone transfer.

*In the early days of the internet, allowing any client to request a zone transfer from a DNS server was a common practice.* *This open approach simplified admin jobs but opened a gaping security hole.* *It meant that anyone, including threat actors, could ask a DNS server for a complete copy of its zone file, which contains a wealth of sensitive information.*

The information obtained from an unauthorized zone transfer can be invaluable to an attacker. 
It reveals a comprehensive map of the target's DNS, including:
- **Subdomains**: A full list of subdomains, many of which may not be linked from the main website or easily discover-able through other means. These hidden subdomains could host dev servers, staging environments, admin panels, or other sensitive resources.
- **IP Addresses**: IP addresses associated with each of the hidden subdomains found, providing potential targets for further recon or attacks.
- **Name Server Records**: Details about the authoritative name servers for the domain, revealing the hosting provider and potential mis-configurations.
#### Remediation
While this vulnerability is common it's important to remember that most DNS server admins have mitigated it. Modern DNS Servers are configured to allow zone transfers only to trusted secondary servers, ensuring that sensitive zone data remains confidential.

However, mis-configurations can still occur due to human error or outdated practices. This is why attempting a zone transfer (with proper authorization) remains a valuable recon technique. Even if unsuccessful, the attempt can reveal information about the DNS server's configuration and security posture.

#### Exploiting Zone Transfers
We want to use **dig** to request a zone transfer:
`chickenbyte@htb[/htb]$ **dig** axfr @nsztm1.digi.ninja zonetransfer.me`
The command above instructs **dig** to request a full zone transfer (**axfr**)from the DNS server responsible for **zonetransfer.me.** If the server is misconfigured and allows the transfer, you'll receive a complete list of DNS records for the domain, including all the subdomains.

```shell-session
chickenbyte@htb[/htb]$ dig axfr @nsztm1.digi.ninja zonetransfer.me

; <<>> DiG 9.18.12-1~bpo11+1-Debian <<>> axfr @nsztm1.digi.ninja zonetransfer.me
; (1 server found)
;; global options: +cmd
zonetransfer.me.	7200	IN	SOA	nsztm1.digi.ninja. robin.digi.ninja. 2019100801 172800 900 1209600 3600
zonetransfer.me.	300	IN	HINFO	"Casio fx-700G" "Windows XP"
zonetransfer.me.	301	IN	TXT	"google-site-verification=tyP28J7JAUHA9fw2sHXMgcCC0I6XBmmoVi04VlMewxA"
zonetransfer.me.	7200	IN	MX	0 ASPMX.L.GOOGLE.COM.
...
zonetransfer.me.	7200	IN	A	5.196.105.14
zonetransfer.me.	7200	IN	NS	nsztm1.digi.ninja.
zonetransfer.me.	7200	IN	NS	nsztm2.digi.ninja.
_acme-challenge.zonetransfer.me. 301 IN	TXT	"6Oa05hbUJ9xSsvYy7pApQvwCUSSGgxvrbdizjePEsZI"
_sip._tcp.zonetransfer.me. 14000 IN	SRV	0 0 5060 www.zonetransfer.me.
14.105.196.5.IN-ADDR.ARPA.zonetransfer.me. 7200	IN PTR www.zonetransfer.me.
asfdbauthdns.zonetransfer.me. 7900 IN	AFSDB	1 asfdbbox.zonetransfer.me.
asfdbbox.zonetransfer.me. 7200	IN	A	127.0.0.1
asfdbvolume.zonetransfer.me. 7800 IN	AFSDB	1 asfdbbox.zonetransfer.me.
canberra-office.zonetransfer.me. 7200 IN A	202.14.81.230
...
;; Query time: 10 msec
;; SERVER: 81.4.108.41#53(nsztm1.digi.ninja) (TCP)
;; WHEN: Mon May 27 18:31:35 BST 2024
;; XFR size: 50 records (messages 1, bytes 2085)
```

