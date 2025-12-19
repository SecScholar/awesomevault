---
author: HackTheBoxAcademy
---
# DNS Tools
DNS recon involves utilizing specific tools designed to query DNS servers and extract information from them.
This is a table that specifies some of the most popular DNS tools used in web recon:

| **Tool**                     | **Key Features**                                                                                        | **Use Cases**                                                                                                                            |
| ---------------------------- | ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `dig`                        | Versatile DNS lookup tool that supports various query types (A, MX, NS, TXT, etc.) and detailed output. | Manual DNS queries, zone transfers (if allowed), troubleshooting DNS issues, and in-depth analysis of DNS records.                       |
| `nslookup`                   | Simpler DNS lookup tool, primarily for A, AAAA, and MX records.                                         | Basic DNS queries, quick checks of domain resolution and mail server records.                                                            |
| `host`                       | Streamlined DNS lookup tool with concise output.                                                        | Quick checks of A, AAAA, and MX records.                                                                                                 |
| `dnsenum`                    | Automated DNS enumeration tool, dictionary attacks, brute-forcing, zone transfers (if allowed).         | Discovering subdomains and gathering DNS information efficiently.                                                                        |
| `fierce`                     | DNS recon and subdomain enumeration tool with recursive search and wildcard detection.                  | User-friendly interface for DNS recon, identifying subdomains and potential targets.                                                     |
| `dnsrecon`                   | Combines multiple DNS recon techniques and supports various output formats.                             | Comprehensive DNS enumeration, identfying subdomains, and gathering DNS records for further analysis.                                    |
| `theHarvester`               | OSINT tool that gathers information from various sources, including DNS records (email addresses).      | Collecting email addresses, employee information, and other data associated with a domain from multiple sources.                         |
| `Online DNS Lookup Services` | User-friendly interfaces for performing DNS lookups.                                                    | Quick and easy DNS lookups, convenient when command-line tools are not available, checking for domain availability or basic information. |
## Domain Information Groper (DIG)
The `dig` command (`Domain Information Groper`) is a utility for querying DNS servers and retrieving various types of DNS records

### Common dig commands

| **Command**                     | **Description**                                                                                                                                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dig domain.com`                | Performs a default A record lookup for the domain.                                                                                                                                                |
| `dig domain.com A`              | Retrieves the IPv4 address (A record) associated with the domain.                                                                                                                                 |
| `dig domain.com AAAA`           | Retrieves the IPv6 address (AAAA record) associated with the domain.                                                                                                                              |
| `dig domain.com MX`             | Finds the mail servers (MX records) responsible for the domain.                                                                                                                                   |
| `dig domain.com NS`             | Identifies the authoritative name servers for the domain.                                                                                                                                         |
| `dig domain.com TXT`            | Retrieves any TXT records associated with the domain.                                                                                                                                             |
| `dig domain.com CNAME`          | Retrieves the canonical name (CNAME) records for the domain.                                                                                                                                      |
| `dig domain.com SOA`            | Retrieves the start of authority (SOA) record for the domain.                                                                                                                                     |
| `dig @1.1.1.1 domain.com`       | Specifies a specific name server to query; in this case it's cloudflares' 1.1.1.1                                                                                                                 |
| `dig +trace domain.com`         | Shows the full path of DNS resolution.                                                                                                                                                            |
| `dig -x 192.168.1.1`            | Performs a reverse lookup on the IP address 192.168.1.1. to find the associated hostname. You may need to specify a name server.                                                                  |
| `dig +noall +answer domain.com` | Display only the answer section of the query output.                                                                                                                                              |
| `dig domain.com ANY`            | Retrieves all available DNS records for the domain (Note: Many DNS servers ignore ANY queries to reduce load an prevent abuse, as per **RFC 8482** https://datatracker.ietf.org/doc/html/rfc8482) |
|                                 |                                                                                                                                                                                                   |
```
chickenbyte@htb[/htb]$ dig google.com

; <<>> DiG 9.18.24-0ubuntu0.22.04.1-Ubuntu <<>> google.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 16449
;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;google.com.                    IN      A

;; ANSWER SECTION:
google.com.             0       IN      A       142.251.47.142

;; Query time: 0 msec
;; SERVER: 172.23.176.1#53(172.23.176.1) (UDP)
;; WHEN: Thu Jun 13 10:45:58 SAST 2024
;; MSG SIZE  rcvd: 54
```
This output can be understood as follows:
1. Header
	1. `;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 16449:` This line indicates the *type* of query (**QUERY**), the successful status (**NOERROR**), and a unique identifies (**16449**) for this specific query.
		1. `;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0`: This describes the flags in the DNS header:
			1. **qr**: Query Response flag - indicates this a response.
			2. **rd**: Recursion Desired flag - means recursion was requested.
			3. **ad**: Authentic Data flag - means the resolver considers the data to be authentic.
			4. The remaining numbers indicate the number of entries in each section of the DNS response: 1 question, 1 answer, and 0 authority records, and 0 additional records.
		2. `;; WARNING: recursion requested but not available`: This indicates that recursion was requested, but the server does not support it.
	2. Question Section
		1. `;google.com. IN A`: This line specifies the question that the DiG asked the domain which was exactly: "What is the IPv4 address (A record) for **google.com**?"
	3. Answer Section:
		1. `google.com. 0 IN A 142.251.47.142`: This is the answer to that query. It indicates that the IP address associated with google.com is 142.251.47.142. The '0' represents the TTL (time to live), indicating how long the result can be cached  before being refreshed.
	4. Footer
		1. `;; Query time: 0 msec`: This shows the time it took for the query to be processed and the response to be received (0 milliseconds).
		2. `;; SERVER: 172.23.176.1#53(172.23.176.1) (UDP)`: This identifies the DNS server that provided the answer and the protocol used (UDP). 
		3. `;; WHEN: Thu Jun 13 10:45:58 SAST 2024`: This is the timestamp of when the query was made.
		4. `;; MSG SIZE rcvd: 54`: This indicates the size of the DNS message received (54 bytes)
An `opt psuedosection` can sometimes exist in a dig query. This is due to Extension Mechanisms for DNS (`EDNS`), which allows for additional features such as larger message sizes and DNS Security Extensions (`DNSSEC`) support.