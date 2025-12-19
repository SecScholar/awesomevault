---
author: HackTheBoxAcademy
---
Web apps have dirs and files that aren't directly linked or visible to users. These hidden resources may contain sensitive info, backup files, config files, or even old vulnerable app versions. Dir and file fuzzing uncovers these hidden assets, providing attackers potential entry points or valuable info for further exploitation

# Uncovering Hidden Assets
Web apps house a treasure trove of hidden resources - directories, files, and endpoints that aren't readily accessible through the main interface. These concealed areas hold valuable info for attackers.
- **Sensitive data**: Backup files, config settings, or logs containing user creds or other confidential info.
- **Outdated content**: Older versions of files or scripts that may be vulnerable to known exploits
- **Development resources**: Test environments, staging sites, or admin panels that could be leveraged for further attacks.
- **Hidden functionalities**: Undocumented features or endpoints that expose unexpected vulnerabilities.
*It's crucial for security researchers and pen testers to find these hidden assets because they provide a deeper understanding of a web apps attack surface and potential vulnerabilities.*

## The importance of finding hidden assets
It's not easy to find hidden assets. Each finding contributes to a picture of the web apps structure and functionality, essential for a thorough security assessment. These hidden areas lack the robust security measures found in public facing components, making them prime targets for exploitation. By proactively identifying these vulnerabilities, you can stay one step ahead of malicious actors

Even if hidden assets don't uncover a vulnerability, the info gleaned can prove invaluable in later stages of a pen test. This could include anything from understanding the underlying technology stack to discovering sensitive data that can be used for further attacks. 

**Directory and file fuzzing** are some of the best ways to uncover these assets. This involves systematically probing web apps with a list of potential dir and file names and analyzing the servers responses to identify valid resources.

## Wordlists
Wordlists are the key component to fuzzing. They provide possible directory and file names the tool will use to prove the web app with. The right wordlist will increase your chances of discovering those assets.
Wordlists are compiled from various sources. This includes scraping the web for common directory and file names, analyzing publicly available data breaches, and extracting directory information from known vulnerabilities. These wordlists are then meticulously crafted, removing duplicates and irrelevant entries to ensure optimal efficiency and effectiveness during fuzzing operations. The goal is to create a comprehensive list of potential directories and file names that will likely be found on web servers, allowing the tester to prove the target for hidden assets.

Tools like **ffuf, wfuzz**, etc, do not have built in wordlists, they are designed to work seamlessly with custom and external wordlist files.

One of the most comprehensive and widely-used wordlist collections is **SecLists** by Daniel Miessler on github. This repository of wordlists is perfect for fuzzing directories and files.

**SecLists** contains wordlists for:
- Common directory and file names
- Backup files
- Configuration files
- Vulnerable scripts
- and more
The most commonly used wordlists for fuzzing web directories and files from **SecLists** are:
- **Discovery/Web-Content/common.txt**: A general purpose wordlist containing a broad range of common dir and file names on web servers. It's an excellent starting point for fuzzing and often yields valuable results
- **Discovery/Web-Content/directory-list-2.3-medium.txt**: An extensive wordlist specifically focused on directory names. A great choice for deep-dives into potential dirs. 
- **Discovery/Web-Content/raft-large-directories.txt**: A massive collection of dir names compiled from various sources. Valuable for thorough fuzzing campaigns.
- **Discovery/Web-Content/big.txt**: A massive wordlist containing both directory and file names. Useful for casting a wide net and exploring a plethora of possibilities.
## Fuzzing 
It's important to understand the process of fuzzing, wordlists are practically trivial to understanding, but fuzzing can be tricky at first.
94.237.122.188:37485
#### ffuf
This is how ffuf works:
1. **Wordlist**: You provide **ffuf** a wordlist containing potential directory or file names.
2. **URL with FUZZ keyword**: You construct a URL with the **FUZZ** keyword as a placeholder where the wordlist entries will be inserted.
3. **Requests**: **ffuf** iterates through the wordlist, replacing the **FUZZ** placeholder keyword in the URL with each entry and sending HTTP requests to the target web server.
4. **Response Analysis**: **ffuf** analyzes the server's responses (status codes, content length, etc.) and filters the results based on your criterial
For example you may use a target URL such as this:
`http://localhost/FUZZ`
**ffuf** will replace **FUZZ** with the wordlist suggestions and then send requests to that URL.

#### Directory Fuzzing
The first step is always directory fuzzing, which helps the tester discover hidden dirs on the web server
For example Here's the ffuf command we'll use:

Directory and File Fuzzing

```shell-session
chickenbyte@htb[/htb]$ ffuf -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -u http://IP:PORT/FUZZ


        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       v2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://IP:PORT/FUZZ
 :: Wordlist         : FUZZ: /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 40
 :: Matcher          : Response status: 200-399
________________________________________________

[...]

w2ksvrus                [Status: 301, Size: 0, Words: 1, Lines: 1, Duration: 0ms]
:: Progress: [220559/220559] :: Job [1/1] :: 100000 req/sec :: Duration: [0:00:03] :: Errors: 0 ::
```

- `-w` (wordlist): Specifies the path to the wordlist we want to use. In this case, we're using a medium-sized directory list from SecLists.
- `-u` (URL): Specifies the base URL to fuzz. The `FUZZ` keyword acts as a placeholder where the fuzzer will insert words from the wordlist.
+ **Extra Note**: `-o` is a great flag for hunting because we want to keep track of our results, this flag will save the results to a file of our choosing
The output of our results will present to you or store in a text file of your choosing, the responses of those requests to those potential directories. Revealing possible entry points for investigation.

#### File Fuzzing
Directory fuzzing focuses on finding folders on the web server, file fuzzing dives deeper into finding specific files within those directories or even in the root of the web app. Web Apps use various file types to serve content and perform different functions. Some of the most common file types found in web servers are:
- **.php**: Files containing PHP code, a popular server-side scripting language.
- **.html**: Files that define the structure and content of web pages.
- **.txt**: Plain text files, often storing simple info or logs.
- **.bak**: Backup files are created to preserve previous versions of files in case of modifications.
- **.js**: Files containing JavaScript code add interactivity and dynamic functionality to web pages.
By fuzzing for common extensions with common file names, we increase the breadth of our search and our chances of discovering files that might be unintentionally exposed or misconfigured, potentially leading to info disclosure or other vulns.

For example, if the website uses PHP, discovering a backup file like **config.php.bak** could reveal sensitive info such as database credentials or API keys. Similarly, finding an old or unused script like **test.php** might expose vulns that attackers could exploit.

Utilize **ffuf** and a wordlist of common file names to search for hidden files with specific extensions.:
Directory and File Fuzzing

```shell-session
chickenbyte@htb[/htb]$ ffuf -w /usr/share/seclists/Discovery/Web-Content/common.txt -u http://IP:PORT/w2ksvrus/FUZZ -e .php,.html,.txt,.bak,.js -v 


        /'___\  /'___\           /'___\       
       /\ \__/ /\ \__/  __  __  /\ \__/       
       \ \ ,__\\ \ ,__\/\ \/\ \ \ \ ,__\      
        \ \ \_/ \ \ \_/\ \ \_\ \ \ \ \_/      
         \ \_\   \ \_\  \ \____/  \ \_\       
          \/_/    \/_/   \/___/    \/_/       

       v2.1.0-dev
________________________________________________

 :: Method           : GET
 :: URL              : http://IP:PORT/w2ksvrus/FUZZ.html
 :: Wordlist         : FUZZ: /usr/share/seclists/Discovery/Web-Content/common.txt
 :: Extensions       : .php .html .txt .bak .js 
 :: Follow redirects : false
 :: Calibration      : false
 :: Timeout          : 10
 :: Threads          : 40
 :: Matcher          : Response status: 200-299,301,302,307,401,403,405,500
________________________________________________

[Status: 200, Size: 111, Words: 2, Lines: 2, Duration: 0ms]
| URL | http://IP:PORT/w2ksvrus/dblclk.html
    * FUZZ: dblclk

[Status: 200, Size: 112, Words: 6, Lines: 2, Duration: 0ms]
| URL | http://IP:PORT/w2ksvrus/index.html
    * FUZZ: index

:: Progress: [28362/28362] :: Job [1/1] :: 0 req/sec :: Duration: [0:00:00] :: Errors: 0 ::
```

The `ffuf` output shows that it discovered two files within the `/w2ksvrus` directory:

- `dblclk.html`: This file is 111 bytes in size and consists of 2 words and 2 lines. Its purpose might not be immediately apparent, but it's a potential point of interest for further investigation. Perhaps it contains hidden content or functionality.
    
- `index.html`: This file is slightly larger at 112 bytes and contains 6 words and 2 lines. It's likely the default index page for the `w2ksvrus` directory.

# Recursive Fuzzing
Basic fuzzing, like what's been discussed in the previous notes, directly under the web root and files within a single is important to know. However, most web apps have a complex structure with multiple nested directories. Manually fuzzing each level would become laborious and time consuming, that's why recursive fuzzing is useful.

### How Recursive Fuzzing Works
Recursive fuzzing will automate fuzzing with depth. This works in a 3 step process:
1. **Initial Fuzzing**: 
	- The fuzzing begins with the top-level directory, typically with web root unless specified otherwise
	- The fuzzer starts sending requests based on the provided wordlists containing the potential directory and file names.
	- The fuzzer analyzes server responses, looking for successful results (e.g. HTTP 200 OK) that indicate an existing directory.
2. **Directory Discovery and Expansion**:
	-  When a directory is found, the fuzzer won't just note it down. It creates a new branch for that dir, essentially appending the directory name to the base URL
	- If the fuzzer found a dir named **admin** at the root level, it's going to create a branch at `http://localhost/admin/`
	- This new branch becomes the starting point for fresh fuzzing process. The fuzzer will iterate through the wordlist, appending each entry to the new branches URL (e.g., `http://localhost/admin/FUZZ`) 
3. **Iterative Depth**:
    - The process repeats for each discovered directory, creating further branches and expanding the fuzzing scope deeper into the web applications structure.
    - This continues until a specified depth limit is reached or no more valid directories are found.

## Why use recursive fuzzing?
Recursive fuzzing is a necessity when dealing with complex web applications:

- **Efficiency**: Automating the discovery of nested directories saves significant time compared to manual exploration.
- **Thoroughness**: It systematically explores every branch of the directory structure, reducing the risk of missing hidden assets.
- **Reduced Manual Effort**: You don't need to input each new directory to fuzz manually; the tool handles the entire process.
- **Scalability**: It's particularly valuable for large-scale web apps where manual exploration would be impractical.

In essence, recursive fuzzing is about **working smarting, not harder**. It allows you to efficiently and comprehensively probe the depth of a web app, uncovering vulnerabilities that might be lurking in its hidden corners.

Adding the **-recursion** flag, this tells **ffuf** to fuzz directories it finds recursively. If **ffuf** discovers an admin directory, it will automatically start a new fuzzing process on `http://localhost/admin/FUZZ`.
	
In fuzzing scenarios where wordlists contain comments (lines starting with #), the **ffuf -ic** option proves invaluable. By enable this option, **ffuf** intelligently ignores commented lines during fuzzing, preventing them from being treated as valid inputs.


