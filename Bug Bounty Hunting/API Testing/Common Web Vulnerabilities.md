---
author: HackTheBoxAcademy
tags:
  - clippings
---
If were pen testing on an internally developed web app or did not find any public exploits for a public web app, we may identify several vulnerabilities. We may also uncover vulns caused by misconfigurations, even in public web apps, since these types of vulns are not caused by the public version of the web app but by a misconfiguration made by the developers.

A good place to see an updated list of the Top Ten vulnerabilities of web apps can be found at (OWASP Top 10)(https://owasp.org/www-project-top-ten/) 
### **Broken Authentication/Access Control**
**Broken authentication** and **broken access control** the most common and most dangerous vulnerabilities for web apps
**Broken authentication** revers to vulns that allow attackers to bypass authentication functions. For example, this may allow an attacker to login without having a valid set of credentials or allow a normal user to become an admin without having the privileges to do so.
**Broken access control** refers to vulns that allow attackers to access pages and features they should not have access to. For example, a normal user gaining access to the admin panel.

For example, **College Management System 1.2** has a simple **Auth Bypass** https://www.exploit-db.com/exploits/47388 vulnerability that allows us to login without an account, by inputting the following for the email field: **' or 0=0 #** and using any password with it.
## **Malicious File Upload**
Another common way to gain foot hold over web apps is through malicious scripts. If the web app has file upload capabilities and does not properly validate or sanitize input from the file upload mechanism, we may upload a malicious script (i.e., **PHP** script), which will allow us to execute commands on the remote server.

Even though this is a basic vuln, many devs are not aware of these threats, so they do not properly check and validate uploaded files
Some times we can bypass even defense mechanisms that are put in place to stop this type of attack.
For example, the WordPress Plugin **Responsive Thumbnail Slider 1.0** can be exploited to upload any arbitrary file, including malicious scripts, by uploading a file with a double extension (i.e. **shell.php.jpgs**)
## **Command Injection**
Web apps can execute local OS commands to perform some operations. For example a a web app may install a plugin of our choosing by executing an OS command that downloads that plugin, using the plugin name provided. If not properly filtered and sanitized, attackers may be able to inject another command to be executed alongside the originally intended command (i.e., as the plugin name), which allows them to directly execute commands on the back end server and gain control over it. This is called **command injection**.
For example, the WordPress Plugin `Plainview Activity Monitor 20161228` has a [vulnerability](https://www.exploit-db.com/exploits/45274) that allows attackers to inject their command in the `ip` value, by simply adding `| COMMAND...` after the `ip` value.
## **SQL Injection (SQLi)**
Another very common vulnerability in web applications is a `SQL Injection` vulnerability. Similarly to a Command Injection vulnerability, this vulnerability may occur when the web application executes a SQL query, including a value taken from user-supplied input.

For example, in the `database` section, we saw an example of how a web application would use user-input to search within a certain table, with the following line of code:

Code: PHP

```php
$query = "select * from users where name like '%$searchInput%'";
```

If the user input is not properly filtered and validated (as is the case with `Command Injections`), we may execute another SQL query alongside this query, which may eventually allow us to take control over the database and its hosting server.

For example, the same previous `College Management System 1.2` suffers from a SQL injection [vulnerability](https://www.exploit-db.com/exploits/47388), in which we can execute another `SQL` query that always returns `true`, meaning we successfully authenticated, which allows us to log in to the application. We can use the same vulnerability to retrieve data from the database or even gain control over the hosting server.

We will see these vulnerabilities again and again in our learning journey and real-world assessments. It is important to become familiar with each of these as even a basic understanding of each will give us a leg up in any information security realm. Later modules will cover each of these vulnerabilities in-depth.