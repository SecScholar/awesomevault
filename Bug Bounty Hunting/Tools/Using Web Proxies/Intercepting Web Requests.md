---
author: HackTheBoxAcademy
---
Once the proxy is configured, we will be able to intercept and manipulate various HTTP requests sent by the web app we are testing. 

We start by learning how to intercept web requests, change them, and then send them through to their intended destination.
# Intercepting Requests
### Burp
In Burp Suite, we navigate to the **Proxy** tab and request interception should be on by default. If we want to let traffic flow through the app while we test, we can toggle the **intercept** feature by clicking on the **Intercept** sub-tab.
Once it has been turned on, we can boot up the pre-configured browser and then visit our target site, which it is often important to have read the contract scope before visiting. 
*If we don't consider the scope before entering the target site with the MITM proxy then we could trigger some alarms or possibly find vulnerabilities that exist outside of the scope of the targets contract.*

Once we have setup the proxy to intercept requests, we can go to our preconfigured browser and visit the site. Upon visiting that site and navigating back to burp, we will see the intercepted request awaiting our next move, which we would probably want to **forward** the request for starters.
### ZAP
In ZAP, intercept is turned off by default, allowing traffic to flow through its proxy freely. It can be seen as the green button on the top bar (green indicating that requests can pass and not be intercepted).
We can click on this button to turn the Request Interception on or off, or we can use the shortcut [CTRL+B] to toggle it on or off:

Then, we can start the pre-configured/configured browser and revisit our target site. We will see the intercepted request in the top-right pane, and we can click on the step (right to the red **break** button) to forward the request:

ZAP also has a powerful feature called the **Heads Up Display (HUD)**, which allows us to control most of the main ZAP features from right within the pre-configured browser. We can enable the **HUD** by clicking its button at the end of the top menu bar

The HUD has several features that we can utilize to our advantage in any testing scenario. For intercepting requests, we can click on the second button from the top on the left pane to turn request interception on

*Note: In some versions of browsers, the ZAP HUD function may not work as intended*
We can choose to **step** to send the request and examine its response and break any further requests or we can choose to **continue** and let the page send the remaining requests. 

The **step** button is helpful when we want to examine every step of the page's functionality, while **continue** is useful when we are only interested in a single request and can forward the remaining requests once we reach our target request.

We choose to **step** to send the request and examine its response and break any further requests, or we can choose to **continue** and let the page send the remaining requests. They **step** button is helpful when we want to examine every step of the page's functionality, while **continue** is useful when we are only interested in a single request and can forward the remaining requests once we reach our target request.

# Manipulating Intercepted Requests
Once the request has been intercepted, it remains hanging until we choose to forward it. 
We can examine the request, manipulate it to make any changes we want, and then send it to it's destination.

This helps us better understand what info a web app is sending in its requests and how it may respond to any changes we make in that request.

There are numerous applications for this in web penetration testing, such as testing for:
1. SQL Injections
2. Command Injections
3. Upload Bypass
4. Authentication Bypass
5. XSS
6. XXE
7. Error handling
8. Deserialization
As well as many, many more possible web vulnerabilities, as we will come to learn.
"They exist, it's our job to find the why, when, where, and how"

Let us turn request interception back on in the tool of our choosing, set the `IP` value on the page, then click on the `Ping` button. Once our request is intercepted, we should get a similar HTTP request to the following :

Code: http

```http
POST /ping HTTP/1.1
Host: 46.101.23.188:30820
Content-Length: 4
Cache-Control: max-age=0
Upgrade-Insecure-Requests: 1
Origin: http://46.101.23.188:30820
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.114 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Referer: http://46.101.23.188:30820/
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Connection: close

ip=1
```
Typically, we can only specify numbers in the **IP** field using the browser, as the web page prevents us from sending any non-numeric characters using front-end JavaScript. 
However, with the power of intercepting and manipulating HTTP requests, we can try using other characters to "break" the application ("breaking" the request/response flow by manipulating the target parameter, not damaging the target web app). If the web app doesn't verify and validate the HTTP requests on the back-end, we may be able to manipulate it and exploit it.

Let us change the **ip** parameter value from **1** to **;ls;** and see how the web application handles our input:
![[ping_manipulate_request.jpg]]
Once we click continue or forward, we see that the response changed from the default ping output to the **ls** output, meaning that we successfully manipulated the request to inject our command:![[ping_inject.jpg]]

This is a basic example of how request interception and manipulation can assist in testing web applications for various vulnerabilities, which is considered an essential tool to be able to test different web applications effectively.
