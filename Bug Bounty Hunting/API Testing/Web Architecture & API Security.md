tags:

- security/pentesting
    
- networking/architecture
    
- api/rest
    
- methodology created: 2025-11-30 status: Study
    

# Web Architecture & API Security Fundamentals

## 1. Executive Summary

Modern web architecture has shifted from monolithic, server-side page generation to a **"One Brain, Many Bodies"** model. In this model, a central server (the Brain) exposes an API that serves raw data to various decentralized client applications (the Bodies), such as mobile apps, dynamic websites, video games, and IoT devices.

For a penetration tester, understanding the distinction between **presentation files** (HTML/CSS), **logic files** (JS), and **data files** (JSON/XML) is critical for identifying the attack surface.

## 2. The Core Architecture: "Create Once, Publish Everywhere"

The necessity of APIs (Application Programming Interfaces) arose from the need to support multiple platforms without rewriting the backend logic for each one.

### The "Brain and Body" Model

|Component|Analogy|Technical Role|
|---|---|---|
|**The Server**|The Kitchen|**Source of Truth.** The centralized hardware/software that stores the database, runs the backend logic, and validates permissions.|
|**The API**|The Order Ticket|**The Universal Language.** A set of rules and endpoints (e.g., `POST /login`) that allows the server to send raw data (JSON/XML) to any client.|
|**The Client**|The Customer|**The Interface.** The decentralized application (Phone App, Website, Game) that consumes the API data and presents it to the human user.|

### The "Restaurant" Analogy

To visualize the traffic flow:

1. **Website (.html):** The Menu. Designed for humans to read. Visuals, layout, aesthetics.
    
2. **API (.json):** The Order Ticket. Designed for the kitchen (server) to read. Precise, standardized, raw data.
    
3. **Web Server:** The Waiter. Transports both the Menu (HTML) and the Ticket (API Data) between the customer and the kitchen.
    

## 3. File Extension Reconnaissance

When testing a web server, the file extensions encountered indicate whether you are interacting with the **Presentation Layer** (Client) or the **Application Layer** (API/Server).

### A. The Data Files: `.json` / `.xml`

These files represent the _state_ or _data_ of the application.

- **Scenario A: Dynamic API Response**
    
    - _Context:_ A request to `/api/user/profile` returns a `.json` blob.
        
    - _Meaning:_ The server executed code, queried a database, and generated this response on the fly.
        
    - _Security Focus:_ **IDOR** (Insecure Direct Object Reference), **Injection** (SQLi), **Logic Bugs**.
        
- **Scenario B: Static Configuration**
    
    - _Context:_ Finding `/config.json` or `/manifest.xml` sitting on the file system.
        
    - _Meaning:_ The server is just hosting a file. No backend logic ran.
        
    - _Security Focus:_ **Information Disclosure** (Leaked API keys, internal paths, version numbers).
        

### B. The Browser Files: `.html` / `.js`

These files represent the _client-side_ application.

- **`.html` (The Skeleton)**
    
    - _Role:_ Provides the structure for the browser to render.
        
    - _Pentest Value:_ Low. Mostly useful for finding commented-out links or old versions of pages.
        
- **`.js` (The Map - CRITICAL)**
    
    - _Role:_ In modern "Single Page Applications" (SPA), the JavaScript file drives the entire site. It contains the instructions on _how_ to talk to the API.
        
    - _Pentest Value:_ **High.**
        
        - Contains the map of the API (endpoints like `/api/v1/admin/delete`).
            
        - Often contains hardcoded secrets (API Keys, AWS Tokens).
            
        - Reveals client-side validation logic (which can be bypassed).
            

> [!abstract] Rule of Thumb
> 
> - **Attack the `.json`** to exploit the Server Logic.
>     
> - **Read the `.js`** to map the Attack Surface.
>     
> - **Review the `.html`** to understand the User Context.
>     

## 4. The Decentralized Application Ecosystem

Because APIs are platform-agnostic, the same vulnerabilities often exist across completely different software.

### The "Write Once, Hack Everywhere" Principle

Since the **Mobile App**, the **Website**, and the **Desktop Game** all talk to the _same_ central API:

1. **Shared Vulnerabilities:** If you find an authentication bypass on the website's API calls, the mobile app is likely vulnerable to the exact same attack.
    
2. **Shadow Features:** A mobile app might have a feature (e.g., "Upload Photo") that the website lacks. However, the API endpoint (`/api/upload`) exists on the server. A pentester can send requests to that endpoint manually, effectively using "Mobile App features" from a desktop environment.
    

### Client-Side Trust Issues

Developers often make the mistake of "hiding" administrative buttons in the UI (Client-Side security).

- _The Mistake:_ Hiding the "Delete User" button in the `.html` for non-admins.
    
- _The Reality:_ The `.js` file still contains the code to call `POST /api/deleteUser`.
    
- _The Exploit:_ An attacker doesn't need the button; they just send the `POST` request directly to the API.
    

## 5. Summary of Relationships

```
graph TD
    User((User))
    
    subgraph Clients ["Decentralized Bodies (The Clients)"]
        Web[Web Browser\n(.html / .js)]
        Mobile[Mobile App\n(iOS / Android)]
        Game[Video Game\n(Console / PC)]
    end
    
    subgraph Network ["The Delivery Mechanism"]
        Request[HTTP Requests\n(GET / POST)]
        Response[Data Payload\n(.json / .xml)]
    end
    
    subgraph Backend ["The Central Brain (The Server)"]
        WebServer[Web Server\n(Nginx / Apache)]
        AppLogic[API / Application\n(Node / Python)]
        DB[(Database)]
    end

    User --> Web
    User --> Mobile
    User --> Game
    
    Web --> Request
    Mobile --> Request
    Game --> Request
    
    Request --> WebServer
    WebServer --> AppLogic
    AppLogic --> DB
    
    DB --> AppLogic
    AppLogic --> Response
    Response --> Web
    Response --> Mobile
    Response --> Game
```

## 6. Practical Methodology

When testing an application, ignore the visuals. Focus on the traffic.

1. **Open Developer Tools:** (F12 or Right Click -> Inspect).
    
2. **Go to the Network Tab:** This shows the "Umbilical Cord."
    
3. **Filter by "Fetch/XHR":** This filters out images and CSS, leaving only the API calls (JSON/XML).
    
4. **Identify the API:** Look for requests returning JSON data. This is the nervous system of the application.
    
5. **Correlate with JS:** If you see a request to `/api/login`, search your loaded `.js` files for that string to find what other endpoints (like `/api/admin`) might be nearby in the code.