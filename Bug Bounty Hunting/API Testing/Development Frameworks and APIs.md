---
author: HackTheBoxAcademy
tags:
  - clippings
---
## **Whats an API?**
An important aspect of back-end web app development is the use of web APIs and HTTP Request parameters to connect the front and back end to be able to send data back and forth between those components.
In order for front end components to interact with the back end they utilize the API to query the back-end component for a specific task with specific input. 
The back-end then performs those tasks and then fully renders the visual output for the user of the browser on the website/web application.
## **Query Parameters**
The common method for sending specific args to the web page is using **GET** and **POST** request parameters which allows the front end components to specify values for specific parameters used in the page for the back end components to process them and respond accordingly.

For instance take a request like this 
```
POST /search.php HTTP/1.1
..SNIP..

item=peaches
```
The **/search.php** page actually takes an **item** parameter, which is used to specify the search item at the bottom of the **POST HTTP** request.
The **GET** request is done through the url '**/search.php?item=peaches**'
Query parameters allow a page to receive various types of input, each of which can be processed differently. 
Web APIs are much more quicker and more efficient to use.

## **Web APIs**
An **application programming interface** is an interface within an app that specifies how the app can interact with other apps.

For web apps, this means it allows remote access to functionality on its required back end components.

These APIs are not exclusive to web apps and are also used in software apps.

Web APIs are accessed over the **HTTP** protocol and are handled and translated through web servers.

Take for instance, a weather web application, it may have a certain API to retrieve the current weather for a certain city. We can request the API URL and pass the city name or city id, and it would return the current weather in a **JSON** object. Another example is Twitter's API, which allows us to retrieve the latest Tweets from a certain account in **XML** or **JSON** formats, and even allows us to send a Tweet "if authenticated"

To enable the use of APIs within a web app, the developers have to develop this functionality on the back end of the web app by using the API standards like **SOAP** or **REST**.

## SOAP
**Simple Object Access** or **SOAP** standard shares data through **XML**, where the request is made in **XML** through an HTTP request, and the response is also returned in **XML**. Front end components are designed to parse this **XML** output properly. 

**SOAP** is useful for transferring structured data or even binary data and is often used with serialized objects, all of which enables sharing complex data between front and back end components and parsing it properly. It's also useful for sharing *stateful* objects, which is becoming more common with modern web apps and mobile apps.
However, **SOAP** is difficult to use for beginners or requires long and complicated requests even smaller queries, like basic **search** or **filter** queries.
This is where the **REST** API standard is useful.

## REST
**Representational State Transfer** or **REST** standard shares data through the URL path 'i.e **search/users/1**' and usually returns the output in **JSON** format 'i.e. userid **1**'.

Unlike query parameters **REST** APIs focus on pages that expect one type of input passed directly through the URL path, without specifying its name or type

This is useful for queries like **search**, **sort**, or **filter**. This is why **REST** APIs break web app functionality into smaller APIs and utilize these smaller API requests to allow the web app to perform more advanced actions, making the web app more modular and salable.

Responses to **REST** API requests are normally made in **JSON** format, and the front end components are then developed to handle this response and render it properly. Other output formats for **REST** include **XML**, **x-www-form-urlencoded**, or even raw data. As seen previously in the **database** section, the following is an example of a **JSON** response to the **GET /category/posts/** API request:
Code: json

```json
{
  "100001": {
    "date": "01-01-2021",
    "content": "Welcome to this web application."
  },
  "100002": {
    "date": "02-01-2021",
    "content": "This is the first post on this web app."
  },
  "100003": {
    "date": "02-01-2021",
    "content": "Reminder: Tomorrow is the ..."
  }
}
```
**REST** uses various HTTP methods to perform different actions on the web app:
- **GET** request to retrieve data
- **POST** request to create data (non-idempotent)
- **PUT** request to create or replace existing data (idempotent)
- **DELETE** request to remove data.