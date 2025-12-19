To use msf, we type msfconsole in the terminal of our choice.
alternatively, msfconsole -q will bring up msfconsole minus the splash image.
Kali Linux and Parrot Security come with msfconsole installed.

We can type the help command to look at all available commands. 

Our tools need to be sharp so one of the first things we need to do is to ensure the modules that compose the framework are up to date.

We used to update msf with msfupdate, but it can now be updated with
`sudo apt update && sudo apt install metasploit-framework`

One of the most useful aspects of msf is that we can begin by searching for a proper exploit for our target. Nevertheless, we need to have a detailed perspective on the target itself before attempting any exploitation. This involves the enumeration process, which precedes any type of exploitation attempt.

For enumeration, we have to look at our target and identify which public-facing services are running on it.
 Questions like:
 - Is it using a HTTP server?
 - Is it using a FTP server?
 - Is it using a SQL DB?
These target typologies vary substantially in the world. We need to scan the target IP address to determine what services are running and what version is installed for each service.

We are going to notice as we go along that versions are the key components during the Enumeration process that will allow us to determine if the target is vulnerable or not. Unpatched versions of previously vulnerable services or outdated code in a publicly accessible platform will often be our entry point into the target system.

## MSF Engagement Structure
The MSF engagement structure can be divided into 5 main categories.
- Enumeration
- Preparation
- Exploitation
- Privilege Escalation
- Post-Exploitation
This division simplifies finding and selecting the right MSF features in a structured way and work with them accordingly. Each of these categories has different sub categories that are intended for specific purposes. These include, for example, Service Validation and Vulnerability Research.

![[MSFES.png]]