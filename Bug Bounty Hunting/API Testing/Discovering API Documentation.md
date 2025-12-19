---
author: HackTheBoxAcademy
tags:
  - clippings
---
Even if it's not openly available, you can still access them by browsing to applications that use the API.
You can do this by using Burp Scanner to crawl the API. 
You can also browse applications manually by using Burp's browser.
Look for endpoints that may refer to API documentation, for example:
- /api
- /swagger/index.html
- /openapi.json
If you identify an endpoint for a resource, make sure to investigate the base path.
A good example is if you identify the resource endpoint at /api/swagger/v1/users/123, then you should investigate these paths.
- /api/swagger/v1
- /api/swagger
- /api