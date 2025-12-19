---
author: HackTheBoxAcademy
---
Web fuzzing is important for detecting vulnerabilities by testing various inputs. It's like automating testing of web apps by providing unexpecting or random data to detect potential flaws that attackers could exploit.

**Fuzzing** and **Brute-Forcing** are different, but it's fine to consider them as similar techniques.

#### Fuzzing vs. Brute-Forcing
- Fuzzing casts a wide net, by feeding the web app with unexpected inputs, malformed data, invalid characters, and nonsensical combos. The goal is to see how the app reacts to strange inputs and uncover potential vulns in handling unexpected data. Fuzzing tools leverage wordlists containing these common patterns, mutations of existing parameters, or even random character sequences to generate a diverse set of payloads.
- Brute-forcing, is targeted. It's focused on systematically trying as many possibilities for a specific input element/value, such as a password or id number. These tools rely on predefined lists or dictionaries to guess the correct value through trial and error.
*Imagine you're trying to open a locked door. Fuzzing would be like throwing everything you can find at the door - keys, screwdrivers, even a rubber duck - to see if anything unlocks it. Brute-forcing would be like trying every combination on a key ring until you find the one that opens the door.*

#### Why Fuzz web apps?
Web apps are the backbone of modern business and communication, handling vast amounts of sensitive data and enabling critical online interactions. Their complexity and interconnectedness make them prime targets for cyberattacks. Manual testing only goes so far in identifying vulns..
- **Uncovering Hidden Vulns**: Fuzzing uncovers vulnerabilities that traditional security testing methods miss. By bombarding a web app with unexpected and invalid inputs, fuzzing triggers unexpected behaviors that reveal hidden flaws in the code.
- **Automating Security Testing**: Fuzzing automates generating and sending test inputs, saving valuable time and resources. This allows security teams to focus on analyzing results and addressing the vulns found.
- **Simulating Real-World Attacks**: Fuzzers mimic attackers techniques, helping you identify weaknesses before malicious actors exploit them. This proactive approach can significantly reduce the risk of a successful attack.
- **Strengthening Input Validation**: Fuzzing identifies weaknesses in input validation mechanisms, which are crucial for preventing common vulns like **SQL Injection** and **XSS**
- **Improving Code Quality**: Fuzzing improves code quality by uncovering those bugs and errors. Devs can use the feedback from fuzzing to write more robust and secure code.
- **Continuous Security**: Fuzzing can be integrated into the **SDLC** as a part of **CI/CD** pipelines, ensuring that security testing is performed regularly and vulnerabilities are caught early in the dev process.


### Essential Concepts
| Concept             | Description                                                                                                                                                          | Example                                                                                                                   |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| `Wordlist`          | A dictionary or list of words, phrases, file names, directory names, or parameter values used as input during fuzzing.                                               | Generic: `admin`, `login`, `password`, `backup`, `config`  <br>Application-specific: `productID`, `addToCart`, `checkout` |
| `Payload`           | The actual data sent to the web application during fuzzing. Can be a simple string, numerical value, or complex data structure.                                      | `' OR 1=1 --` (for SQL injection)                                                                                         |
| `Response Analysis` | Examining the web application's responses (e.g., response codes, error messages) to the fuzzer's payloads to identify anomalies that might indicate vulnerabilities. | Normal: 200 OK  <br>Error (potential SQLi): 500 Internal Server Error with a database error message                       |
| `Fuzzer`            | A software tool that automates generating and sending payloads to a web application and analyzing the responses.                                                     | `ffuf`, `wfuzz`, `Burp Suite Intruder`                                                                                    |
| `False Positive`    | A result that is incorrectly identified as a vulnerability by the fuzzer.                                                                                            | A 404 Not Found error for a non-existent directory.                                                                       |
| `False Negative`    | A vulnerability that exists in the web application but is not detected by the fuzzer.                                                                                | A subtle logic flaw in a payment processing function.                                                                     |
| `Fuzzing Scope`     | The specific parts of the web application that you are targeting with your fuzzing efforts.                                                                          | Only fuzzing the login page or focusing on a particular API endpoint.                                                     |
### Install Go, Python, and PIPX
You need go, python, and pipx for installing fuzzing and brute forcing tools
**pipx** is a cmd line tool simplifying the installation process of python apps. It streamlines the process by creating isolated venvs for each app, ensuring that dependencies don't conflict. That means you can install and run multiple python apps without worrying about compatibility issues. **pipx** makes it easy to upgrade or uninstall applications aswell.

## FFUF
**FFUF (Fuzz Faster U Fool)** is a fast web fuzzer written in Go. It excels in quickly enumerating dirs, files, and params within apps. It's flexibility, speed, and ease of use make it a favorite among security professionals.
`go install github.com/ffuf/ffuf/v2@latest` to install
### Use Cases

| Use Case                         | Description                                                                               |
| -------------------------------- | ----------------------------------------------------------------------------------------- |
| `Directory and File Enumeration` | Quickly identify hidden directories and files on a web server.                            |
| `Parameter Discovery`            | Find and test parameters within web applications.                                         |
| `Brute-Force Attack`             | Perform brute-force attacks to discover login credentials or other sensitive information. |
## Gobuster
Just like **FFUF**, **Gobuster** is a web directory and file fuzzer. Great for beginners.
`go install github.com/OJ/gobuster/v3@latest`
### Use Cases

| Use Case                      | Description                                                                             |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| `Content Discovery`           | Quickly scan and find hidden web content such as directories, files, and virtual hosts. |
| `DNS Subdomain Enumeration`   | Identify subdomains of a target domain.                                                 |
| `WordPress Content Detection` | Use specific wordlists to find WordPress-related content.                               |
## FeroxBuster  
**FeroxBuster** is a fast, recursive content discovery tool written in Rust. It's designed for brute-force discovery of unlinked content in web apps, making it particularly useful for identifying hidden directories and files. It's more of a "forced browsing" tool than a fuzzer like **ffuf**
````shell-session
chickenbyte@htb[/htb]$ curl -sL https://raw.githubusercontent.com/epi052/feroxbuster/main/install-nix.sh | sudo bash -s $HOME/.local/bin
````
### Use Cases

|Use Case|Description|
|---|---|
|`Recursive Scanning`|Perform recursive scans to discover nested directories and files.|
|`Unlinked Content Discovery`|Identify content that is not linked within the web application.|
|`High-Performance Scans`|Benefit from Rust's performance to conduct high-speed content discovery.|#
## wfuzz/wenum
**wenum** is a maintained fork of **wfuzz** which is a highly versatile cli fuzzing tool known for being flexible and customizable. It's particularly well suited for param fuzzing allowing you to test a wide range of input values against web apps and uncover potential vulns in how the proces those params.

If you are using a penetration testing Linux distribution like PwnBox or Kali, `wfuzz` may already be pre-installed, allowing you to use it right away if desired. However, there are currently complications when installing `wfuzz`, so you can substitute it with `wenum` instead. The commands are interchangeable, and they follow the same syntax, so you can simply replace `wenum` commands with `wfuzz` if necessary.

The following commands will use `pipx`, a tool for installing and managing Python applications in isolated environments, to install `wenum`. This ensures a clean and consistent environment for `wenum`, preventing any possible package conflicts:

Tooling

```shell-session
chickenbyte@htb[/htb]$ pipx install git+https://github.com/WebFuzzForge/wenum
chickenbyte@htb[/htb]$ pipx runpip wenum install setuptools
```

### Use Cases

|Use Case|Description|
|---|---|
|`Directory and File Enumeration`|Quickly identify hidden directories and files on a web server.|
|`Parameter Discovery`|Find and test parameters within web applications.|
|`Brute-Force Attack`|Perform brute-force attacks to discover login credentials or other sensitive information.|
