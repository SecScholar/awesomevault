Targets in MSF are unique OS IDs taken from the versions of those specific OS which adapt the selected module to run on that particular version of the OS.
The **show targets** command issued within an exploit module displays all vulnerable targets for that exploit, while issuing the same command in the root menu, outside of any selected module, will let use know that we need to select an exploit module first.
### Selecting a Target
We can change to any exploit, some of these exploits will work on multiple versions.
If we change to one of these exploits like for instance
- MS12-063 Microsoft Internet Explorer execCommand Use-After-Free Vulnerability.
If we also wanted to learn more about this vulnerability, all we have to do is use the **info** command.
This will help us whenever were unsure about the origins or functionality of different exploits or auxiliary modules.
Keep in mind that it's considered best practice to audit our code for any artifact generation or 'additional features', the **info** command should be one of the first steps we take when using a new module.
This allows us to familiarize ourselves with the exploit functionality while assuring a safe, clean working env for both us and our clients.

### MSF - Target Selection
Looking at the description from the **info** command output we get that general understanding of what the exploit will accomplish for us. 
Now we want to check which versions are vulnerable to this exploit. 
```shell-session
msf6 exploit(windows/browser/ie_execcommand_uaf) > options

Module options (exploit/windows/browser/ie_execcommand_uaf):

   Name       Current Setting  Required  Description
   ----       ---------------  --------  -----------
   OBFUSCATE  false            no        Enable JavaScript obfuscation
   SRVHOST    0.0.0.0          yes       The local host to listen on. This must be an address on the local machine or 0.0.0.0
   SRVPORT    8080             yes       The local port to listen on.
   SSL        false            no        Negotiate SSL for incoming connections
   SSLCert                     no        Path to a custom SSL certificate (default is randomly generated)
   URIPATH                     no        The URI to use for this exploit (default is random)


Exploit target:

   Id  Name
   --  ----
   0   Automatic


msf6 exploit(windows/browser/ie_execcommand_uaf) > show targets

Exploit targets:

   Id  Name
   --  ----
   0   Automatic
   1   IE 7 on Windows XP SP3
   2   IE 8 on Windows XP SP3
   3   IE 7 on Windows Vista
   4   IE 8 on Windows Vista
   5   IE 8 on Windows 7
   6   IE 9 on Windows 7
```
We  see that there are several different versions of IE that are vulnerable to this exploit. Leaving this selection to automatic will allow msfconsole to know that it needs to perform it's own service detection on the given target before launching a successful attack.
```shell-session
msf6 exploit(windows/browser/ie_execcommand_uaf) > show targets

Exploit targets:

   Id  Name
   --  ----
   0   Automatic
   1   IE 7 on Windows XP SP3
   2   IE 8 on Windows XP SP3
   3   IE 7 on Windows Vista
   4   IE 8 on Windows Vista
   5   IE 8 on Windows 7
   6   IE 9 on Windows 7


msf6 exploit(windows/browser/ie_execcommand_uaf) > set target 6

target => 6
```
### Target Types
There are so many types of targets. Every target can vary from another by service pack, OS version, and even language version. It all depends on the return address and other parameters in the target or within the exploit module.
The return address varies because a particular language pack changes addresses, a different software version is available, or the addresses are shifted due to hooks. 
It's all determined by the the type of return address required to identify the target.
This address can be **jmp esp**, a jump to a specific register that identifies the target, or a **pop/pop/ret**.
To identify a target correctly we need to :
- Obtain a copy of the target binaries
- Use msfpescan to locate a suitable return address.
