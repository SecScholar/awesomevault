To understand De-Obfuscation, we must understand obfuscation. 
Lets take a look.

# What is Obfuscation?
**Obfuscation** is a technique that is used to make a script more difficult to read by humans but allows it to function the same from a technical point of view, though performance may be slower. This is usually achieved automatically by using an obfuscation tool, which takes code as an input, and attempts to re-write the code in a way that is much more difficult to read, depending on it's design.

For example, code obfuscators often turn the code into a dictionary of all the words and symbols used within the code and then attempts to rebuild the original code during the execution by referring to each word and symbol from the dictionary. The following is an example of JavaScript code being obfuscated:
![[obfuscation_example.jpg]]
Code written in many languages are published and executed without being **interpreted** languages, such as **Python, PHP,** and **JavaScript**. While **Python** and **PHP** usually reside on the server-side and hence are hidden from end-users, **JavaScript** is usually used within browsers at the **client-side**, and the code is sent to the user and executed in cleartext. This is why obfuscation is very often used with **JavaScript**

## Use Cases
There are many reasons why devs may consider obfuscating their code. One common reason is to hide the original code and its functions to prevent it from being reused or copied without the devs permission, making it more difficult to reverse engineer the code's original functionality. Another reason is to provide a security layer when dealing with authentication or encryption to prevent attacks on vulnerabilities that may be found within the code.
**It must be noted that doing authentication or encryption on the client-side is not recommended, as code is more prone to attacks this way.**
The most common usage of obfuscation, is for malicious actors. It's common for attackers and malicious actors to obfuscate their commands and malicious scripts to prevent IDS and IPS from detecting their scripts.