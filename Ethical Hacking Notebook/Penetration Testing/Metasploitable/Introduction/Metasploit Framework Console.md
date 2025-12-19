The msfconsole is the most popular interface for MSF. It's an "all-in-one" centralized console and allows you efficient access to virtually all options available in MSF. Msfconsole is a bit intimidating, however, upon understanding and learning the syntax of the commands, you will learn to appreciate the power of utilizing it.

The  msfconsole brings features to pentesting:
- It's the only supported way to access most features within metasploit
- Provides the CLI environment for the Framework
- Contains the most features and is the most stable MSF interface.
- Full readline support, tabbing, and command completion.
- Execution of external commands in msfconsole.

Both metasploit pro and metasploit framework have an extensive db of available modules to use in assessments. Combined with the use of external commands such as scanners, social engineering toolkit, and payload generators, can turn our setup into a ready-to-strike machine that will allow us to seamlessly control and manipulate different vulnerabilities in the wild with the use of sessions and jobs in the same way we would see tabs on an internet browser.

*The key term here is usability--user experience. The easy with which we can control the ocnsole can improve our learning experience.*

# Understanding the Architecture
To fully operate any tool in cyber-security, we have to look at how its composed. It's a good practice and can offer more insight into what will be going on during our assessments when that tool comes into play. It is essential not to have **any wild cards that might leave you or your client exposed to data breaches.**
That being said, in Parrot Security Edition, the base files for the installation of Metasploit framework can be found under /usr/share/metasploit-framework
#### Data, Documentation, Lib
These are the base files for the framework. The data and the lib are the functioning parts of the msfconsole interface, while the Documentation folder contains all the technical details about the project.
#### Modules
The modules are split into separate categories in the modules directory of metasploit-framework. These categories are simplified for easier understanding, but it is important to study each of these components to discover what each is for.
`ls /usr/share/metasploit-framework/modules`
`auxiliary encoders evasion exploits nops payloads post`
#### Plugins
These offer the pen-tester more flexibility when using the msfconsole since they can easily be manually or automatically loaded as needed to provide extra functionality and automation during our assessment.
```
shell-session-ex
ls /usr/share/metaspliot-framework/plugins

aggregator.rb      ips_filter.rb  openvas.rb           sounds.rb
alias.rb           komand.rb      pcap_log.rb          sqlmap.rb
auto_add_route.rb  lab.rb         request.rb           thread.rb
beholder.rb        libnotify.rb   rssfeed.rb           token_adduser.rb
db_credcollect.rb  msfd.rb        sample.rb            token_hunter.rb
db_tracker.rb      msgrpc.rb      session_notifier.rb  wiki.rb
event_tester.rb    nessus.rb      session_tagger.rb    wmap.rb
ffautoregen.rb     nexpose.rb     socket_logger.rb
```
#### Scripts
This is for meterpreter functionality and other scripts.
```
shell-session-ex
ls /usr/share/metasploit-framework/scripts/

meterpreter  ps  resource  shell
```
#### Tools
These are the command line utilities that can be called directly from the msfconsole menu.
```
shell-session-ex
ls /usr/share/metasploit-framework/tools/
 
context  docs     hardware  modules   payloads
dev      exploit  memdump   password  recon
```
