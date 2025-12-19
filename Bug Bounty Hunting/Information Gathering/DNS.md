---
author: HackTheBoxAcademy
---
An important tool for all different connections made on the internet, **Domain Name System**, or otherwise known as DNS is much like the Internets GPS. The DNS guides our online journey from domain names, to IP addresses. 

Remember:
	Domain names are human readable web sites, some common examples are google.com or duckduckgo.com. 
	These domain names are tied to Internet Protocol Addresses, which are actual devices hosting the websites on their hardware.
Imagine you visited www.example.com
You type the domain into the browser, the computer does not understand the words, so it performs a sequence of steps to acquire that information in a context that it can comprehend/compute.

1. PC acts for directions from your assigned DNS (**DNS Query**): When you enter the domain name, your computer first checks its memory (cache) to see if the IP address has been saved there from a previous visit. If it has not, it reaches out to a DNS resolver, usually provided by your (ISP). However this can also be manually assigned.
2. DNS Resolver checks its map (**Recursive Lookup**): The resolver has also uses a cache and if the IP is not there, it looks through steps toward the DNS hierarchy. It begins by asking a root name server, which is like the librarian of the internet.
3. **Root Name Server Points the Way**: The root server will not know the exact address but knows who to ask "The TLD or Top-Level-Domain". The TLD is responsible for the domains ending (e.g, .com, .org) Which points the resolver in the right direction
4. **TLD Name Server**: TLD servers are like maps for the internet. It's aware of the authoritative name server which is responsible for specific domains were looking for, (e.g, example.com) and sends the resolver there.
5. **Authoritative Name Server Delivers the Address**: The authoritative name server is the final stop. It's like the street address of the website you want. It holds the correct IP address and sends it back to the resolver.
6. **The DNS Resolver Returns the Information**: The resolver receives the IP address and gives it to your computer. It also remembers it within the cache, in case of revisiting.
7. **Your computer connects**: Upon identifying the IP address, it can connect directly to the web server hosting the website, and you can start browsing.
## The Hosts File
The **hosts** file is a text file for mapping host-names to IP addresses. 
*This provides a manual method of domain name resolution that bypasses the DNS process.*
While DNS automates the translation of domain names to IP addresses, the hosts file allows for direct local overrides. This is utilized in development, troubleshooting, or blocking websites.

For windows, we can locate the **hosts** file at
	`C:\Windows\System32\drivers\etc\hosts`
For linux, we can locate the **hosts** file at
	`/etc/hosts`
Lines in this file are written in the following format:
	`<Input IP address>     <Hostname> [<Alias> ..]`
The most common use case for this file is to redirect a domain to a local server for development.:
`127.0.0.1     myapp.local`
Another use case would be to test connectivity by specifying an IP address:
`192.168.1.20   testserver.local`
Or blocking unwanted websites by redirecting them to non-existent IPs.
`0.0.0.0     unwanted-site.com`


Much like a relay race when trying to comprehend how DNS works. 

Your PC starts with the domain name and passes this along to the resolver, where the resolver passes the request to the root server, the TLD server, and finally the Authoritative server, each one  getting closer to the finding the correct IP. Once this IP related to the domain name is found, then it's relayed back down the chain to your computer, allowing you to access the domain through a web browsing client.

## Key DNS Concepts
In a **Domain Name System**, a **zone** is clear part of the domain namespace that a specific unit or admin manages. It's much like a virtual container for a set of domain names.
	For example:
		*Example.com and all of it's subdomains (like mail.example.com or blog.example.com) would typically belong to the same DNS zone.*
The zone file is a text file that resides on a DNS server. This file defines the resource records within this zone, providing crucial info for translating domain names into IP addresses.

To illustrate, here's a simplified example of what a zone file for **example.com** might actually look like.
Code: zone
```dns-zone
$TTL 3600 ; Default Time-To-Live (1 hour)
@       IN SOA   ns1.example.com. admin.example.com. (
                2024060401 ; Serial number (YYYYMMDDNN)
                3600       ; Refresh interval
                900        ; Retry interval
                604800     ; Expire time
                86400 )    ; Minimum TTL

@       IN NS    ns1.example.com.
@       IN NS    ns2.example.com.
@       IN MX 10 mail.example.com.
www     IN A     192.0.2.1
mail    IN A     198.51.100.1
ftp     IN CNAME www.example.com.
```

This file defines the authoritative name servers (**NS** records), mail server (**MX** record), and IP address (**A** records) for various hosts within **example.com** domain.

DNS servers store various resource records, each serving a specific purpose in the domain name resolution process. 


| DNS Concept                    | Description                                                                     | Example                                                                |
| ------------------------------ | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **Domain Name**                | A human-readable label  for a website or other internet resource.               | www.example.com                                                        |
| **IP Address**                 | A unique numerical identifier assigned to each device connected to the internet | 192.10.1.2                                                             |
| **DNS Resolver**               | A server that translates domain names into IP addresses.                        | Your ISP's DNS server or public resolver like Google DNS (8.8.8.8)     |
| **Root Name Server**           | The top-level servers in the DNS hierarchy.                                     | There are 13 root servers worldwide, named A-M: **a.root-servers.net** |
| **TLD Name Server**            | Servers responsible for specific top-level domains (e.g., .com, .org)           | **Verisign** for **.com**, **PIR** for **.org**                        |
| **Authoritative Name Servers** | The server that holds the actual IP address for a domain                        | Often managed by hosting providers or domain registrars.               |
| **DNS Record Types**           | Different types of information stored in DNS.                                   | A, AAAA, CNAME, MX, NS, TXT, etc                                       |
*These are various record types. These records store different types of data associated with domain names, each serving a specific purpose:*

| Record Type | Full Name                 | Description                                                                                                                                 | Zone File Example                                                                                          |
| ----------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **A**       | Address Record            | Maps a hostname to it's IPv4 address.                                                                                                       | **www.example.com.** IN A **192.0.2.1**                                                                    |
| **AAAA**    | IPv6 Address Records      | Maps a hostname to it's IPv6 address.                                                                                                       | **www.example.com.** IN AAAA **2001:db8:85a3::8a2e:370:7334**                                              |
| **CNAME**   | Canonical Name Record     | Creates an alias for a hostname, pointing it to another hostname.                                                                           | **blog.example.com.** IN CNAME **webserver.example.com**                                                   |
| **MX**      | Mail Exchange Record      | Specifies the mail server(s) responsible for handling email for the domain.                                                                 | **example.com.** IN MX 10 **mail.example.com.**                                                            |
| **NS**      | Name Server Record        | Delegates a DNS zone to a specific authoritative name server.                                                                               | **example.com.** IN NS **ns1.example.com.**                                                                |
| **TXT**     | Text Record               | Stores arbitrary text information, often used for domain verification or security policies.                                                 | **example.com.** IN TXT **"v=2pf1 mx -all"** (SPF record)                                                  |
| **SPA**     | Start of Authority Record | Specifies administrative information about a DNS zone, including the primary name server, responsible person's email, and other parameters. | **example.com.** IN SOA **ns1.example.com.** **admin.example.com.** **2024060301 10800 3600 604800 86400** |
| **SRV**     | Service Record            | Defines the hostname and port number for the specific services.                                                                             | **_sip._udp.example.com** IN SRV 10 5 5060 <br>**sipserver.example.com.**                                  |
| **PTR**     | Pointer Record            | Used for reverse DNS lookups, mapping an IP address to a hostname.                                                                          | **1.2.0.192.in-addr.arpa.** IN PTR **www.example.com**                                                     |
**IN** in the zone file examples stand for "Internet". It's a class field in DNS records that specifies the protocol family. In most cases, you'll see "IN" used, as it denotes the IP suite used for most domain names. Other class values exist (e.g., **CH** for Chaosnet, **HS** for Hesiod) but are rarely used in modern DNS configs.
**IN** is simply a convention that indicates that the record applies to the standard internet protocols we use today. While it might seem like an extra detail, understanding its meaning provides a deeper understanding of DNS records structure.

### Why DNS Matters for Web Recon
DNS is not only a technical protocol for translating domain names: it's a critical component of a target's infrastructure that can be leveraged to uncover vulnerabilities and gain access during a penetration test.

- **Uncovering Assets**: DNS records can reveal a plethora of assets related to websites, including subdomains, mail servers, and name server records. For instance, a **CNAME** record pointing to an outdated server (**dev.example.com** CNAME **oldserver.example.com**) could lead to a vulnerable system..
- **Mapping the Network Infrastructure**: You can create a comprehensive map of the target's network infrastructure by analysing DNS data. For example, identifying the NS records for a domain can reveal the hosting provider used, while an A record for **loadbalancer.example.com** can pinpoint a load balancer. This helps you understand how different systems are connected, identify traffic flow, and pinpoint choke points or weaknesses that could be exploited during a penetration test.
- **Monitoring for Changes**: Continuously monitoring DNS records can reveal changes in the target's infrastructure over time. For example, the sudden appearance of a new subdomain (**vpn.example.com**) might indicate a new entry point in to the network, while a **TXT** record containing a value like `_1password=...` strongly suggests the organization is using 1Password, which could be leveraged for social engineering attacks or targeted phishing campaigns.