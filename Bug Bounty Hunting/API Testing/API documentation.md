---
author: HackTheBoxAcademy
tags:
  - clippings
---
APIs are documented for developers so that devs can research how to use and integrate them.

Documentation is able to be created in human-readable and machine-readable forms.

Human-readable docs are designed for developers to understand how to use the API.
	This may include detailed explanations, examples, and usage scenarios. 
Machine-readable docs are designed to be processed by software 
	Used for automating tasks like API integration and validation. This is written in structured formats like JSON or XML
Often publicly available, particularly if the API is intended for use by external developers. If this is the case, start your recon by reviewing the docs.

### Using machine-readable documentation
We are able to use a lot of automated tools to analyze any machine-readable API documentation that you find.
One of the more common ways to do this is to use **Burp Scanner** to crawl and audit Open API documentation in JSON or YAML format.
We can also parse Open API documentation using the Open API Parser BApp.
You may also be able to use a specialized tool to test the documented endpoints, such as **Postman** or **SoapUI**
## Identifying API endpoints
We can gather a lot of intel by browsing the web apps that use the API. This is worth doing even if you have access to the API documentation, because sometimes the documentation can be inaccurate or out of date. 

You can use Burp Scanner to crawl the app, then manually investigate interesting attack surfaces using Burp's browser.

While browsing, look for patterns that suggest API endpoints in the URL structure, such as /api/. Also look out for JavaScript files. 

It's important to also keep an eye out for JavaScript files. These are references to API endpoints that you haven't triggered directly via the web browser.
Burp Scanner automatically extracts some endpoints during crawls, but for a more heavy weight extraction, use the **JS Link Finder** BApp

You can also manually review JavaScript files in Burp

### Interacting with API endpoints
Once we have located API endpoints, interact with them using Burp Repeater and Burp Intruder. This allows you to observe the API's behavior and discover additional attack surface. For example, you could investigate how the API responds to changing the request or HTTP method and media type.
Inspecting the responses to manipulating the requests at these endpoints can sometimes include information that you can use to construct a valid HTTP request.
### Identifying supported HTTP methods
The HTTP method specifies the action to be performed on a resource.
- GET - Retrieve data from a resource
- PATCH - Applies partial changes to a resource
- Options - Retrieves info on the types of request methods that can be used on a resource.
An API endpoint supports different HTTP methods. Therefore, it's important to test all potential methods when you're investigating API endpoints. This may enable you to identify additional endpoint functionality, opening up more attack surface.
 For example, the endpoint /api/tasks may support the following methods
 - GET /api/tasks - Retrieves a list of tasks
 - POST /api/tasks - Creates a new task
 - DELETE /api/tasks/1 - Deletes a task.
You can use the built-in **HTTP verbs** list in Burp Intruder to auto-cycle through a range of methods.
	**Note**: *When testing different HTTP methods, target low-priority objects. This helps ensure that you avoid unintended consequences, for example altering critical items or creating excessive records.*
### Identifying supported content types
API endpoints have a way of expecting data in a specific format. They may behave differently depending on the content type of the data provided in a request. Changing the content type may enable you to:
- Trigger errors that disclose useful info
- Bypass flawed defenses
- Take advantage of differences in processing logic. For example, an API may be secure when handling JSON data but susceptible to injections attacks when dealing with XML.
In order to change the content-type, we would modify the Content-Type header, then reformat the request body accordingly.
We can use the Content type converter BApp to auto convert data submitted within requests between XML and JSON.
