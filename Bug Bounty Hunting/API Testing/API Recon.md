---
author: HackTheBoxAcademy
tags:
  - clippings
---
To start seeking API testing, you need to find as much info about the API as possible to discover its attack surface. 

To begin you start by identifying API endpoints, these are the locations where an API receives requests about a specific resource on it's server. For example, consider this GET request:
`GET /api/books HTTP/1.1 Host: example.com`
We can see that the endpoint to this request is /api/books
This results in an interaction with the API to retrieve a list of books from a library. 
Another API endpoint may be, for example /api/books/mystery, which would retrieve a list of mystery books.

Once you have mapped out all of the endpoints, you need to determine how to interact with them. This allows you to create valid HTTP requests to test the API.
For example, you should find out information about the following:

- The input data the API processes, including both compulsory and optional parameters.
- The types of requests the API accepts, including supported HTTP methods and media formats.
- Rate limits and authentication mechanisms.
