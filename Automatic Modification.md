If we want to apply modifications to all outgoing HTTP requests or all incoming HTTP responses in certain situations. In these cases, we can utilize auto mods based on rules we set, so the web proxy tools will automatically apply them.
# Auto request mod
For example, we can choose to match any text with our requests, either in the request header or the body, then replace them with a different text.
For demonstration, we'll replace **User-Agent** with **HackTheBox Agent 1.0**, which may be handy in cases where we may be dealing with filters that block certain User-Agents

# Burp Match and Replace