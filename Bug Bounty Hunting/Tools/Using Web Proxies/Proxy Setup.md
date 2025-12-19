---
author: HackTheBoxAcademy
---
Once you have installed your preferred testing environment (**Burp Suite**, **ZAP**, or **Caido**) you need to configure the proxy connections or decide to use the pre-configured browser.

We can setup these tools as a proxy for any application, such that all web requests be routed through them so that we can manually examine what web requests an app is sending and receiving. 
This enables us to understand what the app is doing in the background and allows us to perform testing on these requests and review said responses.

# Pre-Configured Browser
If we choose to use a pre-configured browser, the proxy should be configured in the browser with the CA certificates pre-installed to it. 

# Proxy Configuration
In many cases, we will want to use a real browser for testing and that's still possible. For example, we can test on Firefox, chrome, and more. It's as simple as manually searching for the proxy settings in the browser and setting the proxy listening address and port. Another method that is less conflicting with the browsers configuration, you can install a third party extension for this like **Foxy Proxy** to change the listening address for the proxy. 
	To set the proxy in that extension, go to the options setting, click add, then use the local host address as the IP and use 8080 as the port, and name it exclusive to whichever software you use to test with. Once this is added, we can switch to that proxy when we are ready.
# Configuring Certificate Authority
We also need to install a web proxy certificate authority. This step is crucial to validating requests from the web application testing software. If we don't set this up, some HTTPS traffic may not be properly routed or we may need to click accept every time Firefox needs to send an HTTPS requests.

We can install the web proxy certificate by going to the proxy settings in burp by downloading it from the proxy configuration menu or in ZAP we would download it from the Dynamic SSL Certificate found in the Options submenu of the Tools Menu.
We can also create a new cert by clicking generate, this will reset the public key in the certificate. 

In order to install certificates in firefox, we want to browse to `about:preferences#privacy`
scrolling to the bottom, and clicking view certificates.
Afterwards, we need to select the **Authorities** tab, and then click on **import**, and select the download CA certificate:

Finally, we must select **Trust this CA to identify websites** and **Trust this CA to identify email users**, and then click OK:

Once we install the certificate and configure the Firefox proxy, all Firefox web traffic will start routing through our web proxy.