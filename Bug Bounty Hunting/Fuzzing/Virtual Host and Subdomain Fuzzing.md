---
author: HackTheBoxAcademy
---
Subdomains have pivotal roles in organization and management of web content.

**Virtual Hosting** allows multiple websites or domains to be served from a single server or internet protocol address. Each of these **vhosts** are associated with a unique domain name or hostname.

*When a client sends an HTTP request, the server for the website examines the **Host** header to determine which vhost's content to deliver. This facilitates efficient resource utilization and cost reduction, allowing the multiple websites to share the same server infrastructure.*

Subdomains, being the extensions of a primary domain name, create a hierarchical structure within the domain. They are used to organize different sections or services within a website. For example, **blog.example.com** and **shop.example.com** are subdomains of the main domain **example.com**. Unlike vhosts, subdomains are resolved to specific IP addresses through DNS records.

| **Feature**        | **Virtual Hosts**                                                        | **Subdomains**                                                              |
| ------------------ | ------------------------------------------------------------------------ | --------------------------------------------------------------------------- |
| Identification     | Identified by the **Host** header in HTTP requests.                      | Identified by DNS records, pointing to specific IP addresses.               |
| **Purpose**        | Primarily used to host multiple websites on a single server.             | Used to organize different sections or services within a website.           |
| **Security Risks** | Misconfigured vhosts can expose internal applications or sensitive data. | Subdomain takeover vulnerabilities can occur if DNS records are mismanaged. |

# Gobuster

**Gobuster** can perform directory/file and DNS busting. This means it systematically probes target web servers or domains to uncover hidden directories, files, and subdomains, making it a valuable asset in security assessment and penetration testing.

**Gobuster's** flexibility extends to fuzzing for various types of content:
- **Directories**: Discover hidden directories on a web server.
- **Files**: Identify files with specific extensions (e.g., **.php**, **.txt**, **.bak**).
- **Subdomains**: Enumerate subdomains of a given module.
- **Virtual Hosts (vhosts)**: Uncover hidden virtual hosts by manipulating the **Host** header.

To quickly add a vhost and it's IP to your hosts file for testing purposes, use echo.
`chickenbyte@htb[/htb]$ echo "IP inlanefreight.htb" | sudo tee -a /etc/hosts `

and remember to specify "vhost" in the go buster command if you're vhost enumerating or fuzzing and remember to --append-domain 

`chickenbyte@htb[/htb]$ gobuster vhost -u http://inlanefreight.htb:81 -w /usr/share/seclists/Discovery/Web-Content/common.txt --append-domain`

lets dissect this command string
- **gobuster vhost**: This flag specifies gobuster's vhost fuzzing mode, instructing it to focus on discovering vhosts rather than directories or files.
- -u http://inlanefreight.htb:81 : This specifies the base URL of the target server. **Gobuster** will use this URL as the foundation for constructing requests with different vhosts names. In this example, the target server is located at **inlanefreight.htb** and listens on port 81.
- **-w /usr/share/seclists/Discover/Web-Content/common.txt**: This points to the wordlist file that **gobuster** will use to generate potential vhost names. The **common.txt** wordlist from SecLists contains a collection of commonly used vhost names and subdomains.
- **--append-domain**: This crucial flag instructs **Gobuster** to append the base domain (**inlanefreight.htb**) to each word in the wordlist. This ensures that the **Host** header in each request includes a complete domain name (e.g., **admin.inlanefreight.htb**), which is essential for vhost discovery.

Gobuster takes each word from the wordlist, appends the base domain to it, and then sends an HTTP request to the target URL with that modified **Host** header. By analyzing the server's response (e.g., status codes, response size), **Gobuster** can identify valid **vhosts** that might not be publicly advertised or documented.

After running that scan, we would see a line of results as long as the IP and domain it's associated with are inside the /etc/hosts file, and you remember to specify the target URL port.

We want to look for vhosts found with the **200** status code. In HTTP, a 200 status indicates a successful response, suggesting that the vhost is valid and accessible. For instance, the line Found: admin.inlanefreight.htb:81 Status: 200 [Size: 100] ** indicates that the vhost **admin.inlanefreight.htb** was found and responded to successfully.

Let's break down the `Gobuster` subdomain fuzzing command:

Virtual Host and Subdomain Fuzzing

```shell-session
chickenbyte@htb[/htb]$ gobuster dns -d inlanefreight.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt 
```

- `gobuster dns`: Activates `Gobuster's` DNS fuzzing mode, directing it to focus on discovering subdomains.
- `-d inlanefreight.com`: Specifies the target domain (e.g., `inlanefreight.com`) for which you want to discover subdomains.
- `-w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt`: This points to the wordlist file that `Gobuster` will use to generate potential subdomain names. In this example, we're using a wordlist containing the top 5000 most common subdomains.

Under the hood, `Gobuster` works by generating subdomain names based on the wordlist, appending them to the target domain, and then attempting to resolve those subdomains using DNS queries. If a subdomain resolves to an IP address, it is considered valid and included in the output.

Running this command, `Gobuster` might produce output similar to:

Virtual Host and Subdomain Fuzzing

```shell-session
chickenbyte@htb[/htb]$ gobuster dns -d inlanefreight.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt 

===============================================================
Gobuster v3.6
by OJ Reeves (@TheColonial) & Christian Mehlmauer (@firefart)
===============================================================
[+] Domain:     inlanefreight.com
[+] Threads:    10
[+] Timeout:    1s
[+] Wordlist:   /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
===============================================================
Starting gobuster in DNS enumeration mode
===============================================================
Found: www.inlanefreight.com

Found: blog.inlanefreight.com

...

Progress: 4989 / 4990 (99.98%)
===============================================================
Finished
===============================================================
```

In the output, each line prefixed with "Found:" indicates a valid subdomain discovered by Gobuster.

Note: In the latest Gobuster release, `-d` now sets the delay between requests, not the domain. Use `--do` or `--domain` to specify the target domain if you are using the latest version.