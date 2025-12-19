This methodology is based around PDTM or Project Discovery Tool Management github repository that is a tool used to manage a kit of reconnaissance tools for web application testing and bug bounty hunting

# Reconnaissance
Recon in web application testing is generally divided into two main parts or pillars that go hand in hand with each other.
1. **Asset Discovery**: The process of mapping the target's entire **attack surface** to identify all potential entry points. In bug bounties, this is strictly defined by the program's **Scope** (identifying what is "In-Scope" vs. "Out-of-Scope").
	1. **Root Domains & Subdomains:**
	    - Identifying the apex domain (e.g., `example.com`) and enumerating all subdomains (vertical correlation).
	    - _Note:_ Look for dev, staging, or test environments (e.g., `dev.example.com`).        
	2. **IP Addresses & Ranges:**    
	    - Individual IPs and CIDR ranges.
	    - **ASNs (Autonomous System Numbers):** Identifying IP blocks owned specifically by the organization.     
	3. **Cloud Infrastructure:**
	    - Publicly accessible storage buckets (AWS S3, Azure Blobs, Google Cloud Storage).
	    - Hosted instances or serverless endpoints.   
	4. **Source Code Repositories:**
	    - Public GitHub, GitLab, or Bitbucket repositories managed by the organization or its developers.
	    - _Goal:_ Finding hardcoded secrets, credentials, or logic flaws.
	5. **Mobile Applications:**
	    - Android (APKs) and iOS (IPAs) binaries listed in app stores.
	    - _Note:_ Often contain unique API endpoints not visible on the web frontend.
	6. **Port Scan Results:**
	    - Open ports and the **Services/Versions** running on them (e.g., an outdated SSH version or a forgotten Jenkins instance on port 8080).
	7. **Acquisitions & Mergers:**
	    - Subsidiary companies owned by the main target (check the bounty policy if these are in-scope).
2. **Content Discovery**: The process of uncovering valid paths, files, and functionalities _within_ the assets identified in Phase 1. This is often where you transition from passive info gathering to active interaction (fuzzing).
	1. - **Directory & File Enumeration (Fuzzing):**
	    - Brute-forcing URL paths to find hidden resources (e.g., `/admin`, `/backup`, `.env`, `.git`).
	    - Identifying configuration files (`robots.txt`, `sitemap.xml`, `security.txt`).
	2. **Technology Stack Fingerprinting:**
	    - Identifying the software, frameworks, and versions running on the target (e.g., CMS type, Web Server version, JavaScript frameworks).
	    - _Goal:_ Mapping known vulnerabilities (CVEs) to the specific versions detected.
	3. **API Endpoint Discovery:**
	    - Locating API documentation (Swagger/OpenAPI specs).
	    - Identifying undocumented API routes (e.g., `/api/v1/user`, `/graphql`).
	4. **JavaScript Analysis:**
	    - Parsing client-side `.js` files to find hardcoded API routes, secrets, or comments left by developers.
	    - _Goal:_ Finding endpoints that are not linked from the main UI. 
	5. **Parameter Discovery:**
	    - Fuzzing for hidden GET/POST parameters that might change application behavior (e.g., `?debug=true`, `?admin=1`).
	6. **Historical Content:**
	    - Using archives (Wayback Machine) to find old endpoints or files that have been deleted but might still be accessible or reveal past configurations.
## Asset Discovery
Starting with asset discovery is important. You want to begin by identifying any subdomains that may lie within the domain. 
A good way to go about doing this is by using subfinder.
Say our target was at example.com
We would want to use `subfinder -d example.com` or some variation of this that preferably puts the subdomains in a file to keep the information gathered organized.
**subfinder** is an incredibly useful tool for reconnaissance that can be combined with other tools by populating the configuration file for it.