---
author: HackTheBoxAcademy
---

### Virtual Hosting – The “Name‑Based” Web‑Server Trick

Think of an IP address as a **phone number** and a website as a **business**.  
If a single phone number could route calls to many different businesses depending on the **caller’s request** (e.g., “I’d like to talk to *example.com*”), then one phone number could serve many businesses.  
Virtual hosting works exactly that way for the Web:

- **One IP address** (the phone number)
- **Many domain names / URLs** (the businesses)
- **A single web‑server** (the receptionist that knows which business to hand the call to)

---

## 1. How does it work?

When a browser wants to load `http://example.com`, it does the following:

1. **DNS lookup**  
   - `example.com` → IP `192.0.2.10`

2. **TCP connection**  
   - Browser opens a connection to `192.0.2.10` on port 80 (HTTP) or 443 (HTTPS).

3. **HTTP request**  
   - Browser sends the request line:  
     ```
     GET / HTTP/1.1
     Host: example.com
     ```
   - The `Host:` header tells the server which domain the browser is asking for.

4. **Server decision**  
   - The web‑server inspects the **Host header** (or the IP address, depending on configuration) and routes the request to the correct virtual host block that has been configured for `example.com`.

---

## 2. Types of Virtual Hosting

| Type | How it distinguishes sites | Pros | Cons |
|------|----------------------------|------|------|
| **Name‑based** | Uses the `Host:` header (domain name) | • Uses single IP address for many sites <br>• Cheap (no extra IPs needed) | • Requires HTTPS support for each domain (SNI needed) <br>• Some very old clients can’t handle it |
| **IP‑based** | Uses a different IP address for each site | • Simple for HTTPS (no SNI) <br>• No need to parse headers | • Requires many IP addresses <br>• Costly on IPv4 |
| **Path‑based** | Uses the URL path to distinguish apps | • Useful for single‑app servers <br>• No extra IPs needed | • Harder to secure (all share same cert) <br>• Path collisions can happen |

> **Note:** In practice, most modern web‑servers (Apache, Nginx, IIS, etc.) use **name‑based virtual hosting** because it’s efficient and scales well with IPv4 scarcity.

---

## 3. Common Web‑Server Configurations

### Apache (HTTPD)

```apache
# VirtualHost for example.com
<VirtualHost *:80>
    ServerName example.com
    DocumentRoot /var/www/example
    # other directives...
</VirtualHost>

# VirtualHost for another.com
<VirtualHost *:80>
    ServerName another.com
    DocumentRoot /var/www/another
</VirtualHost>
```

- The `*` tells Apache to listen on all IPs on port 80.
- The `ServerName` (and optionally `ServerAlias`) matches the `Host:` header.

### Nginx

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/example;
    # ...
}

server {
    listen 80;
    server_name another.com;
    root /var/www/another;
}
```

- Nginx uses the `server_name` directive to choose the right block.

### IIS (Windows)

- Uses **Host Headers** in the Site bindings: you bind `example.com` to the site, and IIS picks the correct one based on the request’s Host header.

---

## 4. Why Use Virtual Hosting?

| Reason | Explanation |
|--------|-------------|
| **IP Address Conservation** | A single IP can host dozens or hundreds of sites, saving the limited IPv4 space. |
| **Cost‑Effective** | No need to buy extra IPs or run multiple server instances. |
| **Simplified Deployment** | You can deploy new sites without changing the network configuration. |
| **Security Isolation** | Each site can have its own SSL/TLS certificate, access controls, and logging. |
| **Load Balancing & Failover** | Behind a load balancer, each virtual host can be served by multiple backend servers. |

---

## 5. Things to Watch Out For

| Issue | How to Mitigate |
|-------|-----------------|
| **HTTPS without SNI** | Older browsers (pre‑2011) don’t support SNI. You’ll need either a dedicated IP per cert or use a modern TLS provider that supports multiple certs on the same IP. |
| **Port Conflicts** | If you bind a virtual host to a non‑standard port, clients must specify that port in the URL. |
| **Caching & Cookies** | Browsers share cookies across subdomains. Use `SameSite`, `Domain`, and `Path` attributes carefully. |
| **DNS Misconfiguration** | If the DNS points to the wrong IP, all virtual hosts fail. Always double‑check your zone files. |
| **Reverse Proxies** | When using a reverse proxy (e.g., Cloudflare, AWS ALB), ensure it passes the original Host header or rewrites it appropriately. |

---

## 6. Quick Analogy Recap

| Web‑world | Phone‑world |
|-----------|-------------|
| IP address | Phone number |
| Domain name (example.com) | Business name |
| Host header | Caller’s request |
| Virtual host block | Receptionist routing call |

When you call a phone number that serves many businesses, you tell the receptionist which business you want to speak with. The receptionist then connects you to the right one. In the same way, the web‑server reads the `Host:` header to decide which site’s files and configuration to serve.

---

### Bottom Line

**Virtual hosting** lets a single web‑server, on a single IP address, host multiple independent websites or applications by examining the *Host* header (or IP address) in the HTTP request. This is the standard way to share IPs among many domains and is supported by all major web‑servers. It’s a cost‑efficient, scalable solution that keeps your IP address footprint small while delivering each site exactly as if it had its own dedicated IP.

## 1.  Virtual Hosting in One Sentence  
A single **IP address** can run many separate “websites” by looking at the **Host header** (the domain name you typed) and deciding which site to serve.  
Think of it as a single phone line that can connect you to dozens of different businesses depending on what you say the business is called.

---

## 2.  Why It Matters for a Bug‑Bounty Hunter

| What a bug‑bounty hunter cares about | Virtual‑hosting connection |
|-------------------------------------|-----------------------------|
| **Discover all the “targets” on a given IP** | Each virtual host can hide an independent app, admin panel, or staging environment. |
| **Test host‑header‑based attacks** | The Host header is a classic injection vector. |
| **Look for internal services that aren’t DNS‑visible** | You can reach them by sending the proper Host header, even if they never appear in public DNS. |
| **Check for open redirects / SSRF / XSS that depend on the host** | Some frameworks build URLs from `$_SERVER['HTTP_HOST']`. |
| **Find “bypasses” that rely on the host being a specific value** | A site may refuse login for `example.com` but allow it for `admin.example.com`. |

So, *virtual hosting* is a gold‑mine for enumeration, exploitation, and discovering hidden parts of the attack surface.

---

## 3.  Quick‑Start Tool Flow

| Step | What to do | Tool(s) |
|------|------------|---------|
| 1. Enumerate DNS subdomains | Find anything that *could* be a virtual host | `subfinder`, `assetfinder`, `dnsx` |
| 2. Enumerate non‑DNS hosts (HTTP hosts) | Guess hostnames that live on the same IP | `httpx`, `dirsearch`, `ffuf` |
| 3. Send requests with custom Host header | Trigger potential Host‑header vulnerabilities | Burp, `curl`, `httpie`, `httpx -H "Host: {}"` |
| 4. Look for sensitive pages / misconfigurations | Search for admin, API, dev, staging, etc. | `gau`, `waybackurls`, `gobuster`, manual checks |

> **Tip:** Run `httpx -l <subdomains>.txt -H "Host: {}"` against the IP you discovered. It will ping every host and list any that respond.

---

## 4.  Typical Host‑Header Attacks in Bug‑Bounty

| Attack | What it does | When you can exploit it | Example test |
|--------|--------------|------------------------|--------------|
| **Host Header Injection** | Use an arbitrary Host header in a request. Server may echo it back, build URLs, or log it. | Site uses `$_SERVER['HTTP_HOST']` unsanitized. | `curl -H "Host: evil.com" http://192.0.2.10/admin` |
| **Open Redirect** | Server redirects to the Host header value. | App builds `http://{Host}/redirect?url=` | `curl -v -H "Host: http://evil.com" http://192.0.2.10/redirect` |
| **SSRF** | Host header used in backend requests (e.g., to an API). | Server fetches resources from `http://{Host}` | `curl -H "Host: 127.0.0.1" http://192.0.2.10/api` |
| **Authentication Bypass** | Some apps allow login only for certain hosts. | Auth logic uses host check | `curl -H "Host: staging.example.com" http://192.0.2.10/login` |
| **Cookie Leaks / Same‑Origin Policy Bypass** | Host header changes the “origin” seen by the browser. | App relies on origin for CSRF protection | Use Burp to change Host header to your domain and try a CSRF payload |
| **File‑inclusion / Directory Traversal via Host** | Some frameworks include files based on the host. | App uses `include("{$_SERVER['HTTP_HOST']}.php")` | `curl -H "Host: ../../../../etc/passwd" http://192.0.2.10/` |

---

## 5.  Walk‑through: Finding a Hidden Admin Panel

1. **Find the IP**  
   ```bash
   dig +short example.com
   # → 203.0.113.45
   ```

2. **Check known virtual hosts**  
   ```bash
   httpx -l hosts.txt -H "Host: {}" -ports 80,443 -o valid-hosts.txt
   ```

3. **Try a few common names**  
   ```bash
   for h in admin api staging dev; do
       curl -s -o /dev/null -w "%{http_code}" -H "Host: $h.example.com" http://203.0.113.45 | grep 200
   done
   ```

4. **Spot a 200** → You’ve hit `admin.example.com`.  
   Test for authentication bypass or other CVEs.

5. **If you hit 200 but see a generic 404 page** → That’s still a target!  
   Maybe the app expects a cookie or referrer. Try to exploit host‑header injection.

---

## 6.  Common Pitfalls & Mitigations

| Pitfall | What can go wrong | How to avoid |
|---------|------------------|--------------|
| **Assuming all virtual hosts are listed in DNS** | You’ll miss internal or staging subdomains. | Enumerate HTTP hosts with custom Host headers. |
| **Over‑trusting the `Host` header** | SSRF, open redirect, auth bypass. | Strictly whitelist allowed hosts. Reject non‑matching values. |
| **Ignoring HTTPS / SNI** | Some hosts only respond over TLS. | Use `-s` flag in `httpx` or `curl --resolve`. |
| **Relying on “404” to mean “not found”** | A “custom 404” might still contain secrets. | Grab the response body, run it through a content scanner. |
| **Ignoring `X-Forwarded-Host`** | Proxies sometimes set this header. | Check it too if the app relies on it. |

---

## 7.  Quick Checklist for a Bug‑Bounty Sprint

1. **DNS Enumeration** – `subfinder`, `assetfinder`.
2. **HTTP Host Enumeration** – `httpx -l subdomains.txt -H "Host: {}"`.
3. **Host Header Injection Tests** – `curl -H "Host: <evil>" <target>`.
4. **Open Redirect & SSRF Scans** – `gobuster -u http://<IP>/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -H "Host: <evil>"`.
5. **Validate Authentication Rules** – test with `admin`, `dev`, `api` as host.
6. **Document Findings** – screenshots, logs, payloads.
7. **Patch‑Check** – check the CVE database for known host‑header exploits on the same framework/version.

---

## 8.  Bottom‑Line Takeaway

- **Virtual hosting** is simply a way to run multiple “websites” on the same IP, using the Host header to decide which one to serve.
- For a bug‑bounty hunter, this means:
  - **More targets** may exist on a single IP than the public DNS shows.
  - The **Host header** is a *classic* injection point that can lead to SSRF, open redirects, auth bypass, and even hidden admin interfaces.
- The easiest way to turn this into a findable and exploitable surface is to **enumerate HTTP hosts** (send many Host headers to the IP) and then **run host‑header‑based attack templates** against anything that responds.

With the right tools and a systematic flow, you can turn a “single‑IP” into a *whole playground* of possible vulnerabilities. Happy hunting!