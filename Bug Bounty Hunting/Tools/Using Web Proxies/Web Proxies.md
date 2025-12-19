---
author: HackTheBoxAcademy
---
Most modern web and mobile apps work by connecting to back-end servers to communicate data and then process that data on the users device through said application (think web browsers, mobile downloaded applications, software)

*Testing web requests to back-end servers make up the bulk of Web App Pen Testing* this includes concepts that apply both web and mobile applications.
We use **Web Proxies** to capture requests and traffic passing between apps and back-end servers to as well as manipulate the requests for testing purposes.

## What are Web Proxies?
**Web Proxies** are tools that can be setup between a browser/mobile app and a backend server to capture and view all the requests being sent between those connections, essentially "acting" as a (MITM/Man-in-the-Middle) toolset.

*Web Proxies work with web ports such as , but not limited to only, **HTTP/80** and **HTTPS/443***

Web proxies are essential to web application pen testing.
They significantly simplify the process of capturing and replaying requests compared to earlier CLI-based tools

Once web proxy is setup, we can see all HTTP requests made by an application and all of how they communicate with the back-end server. Furthermore, we can intercept those requests and responses and modify the data to see how the server handles that modification/manipulation.

## Use Case
The primary use of a web proxy is to capture and replay web requests, they also have more features to enable different use cases. For instance, we can use web proxies for:
- Web application vulnerability scanning
- Web fuzzing
- Web crawling
- Web application mapping
- Web request analysis
- Web configuration testing
- Code reviews
Two of the most common web proxy tools that web pen testers should know are: **Burp Suite** and **Zaproxy**

## Burp Suite
**Burp Suite (Burp)** is the most common web proxy, with the most interactive user interface and a built in browser for testing applications. There are however limited features in the community edition. **Paid only** features are:
- Active web app scanner
- Fast Burp Intruder
- The ability to load certain Burp Extensions
## OWASP Zed Attack Proxy (ZAP)
This is another common web proxy tool, it's free and open-source so it's maintained by the community. Furthermore it has no paid-only features like burp suite. It has grown over the past few years and is quickly gaining more recognition in the markets as the leading open source web proxy tool initiated by **OWASP - Open Web Application Security Project**