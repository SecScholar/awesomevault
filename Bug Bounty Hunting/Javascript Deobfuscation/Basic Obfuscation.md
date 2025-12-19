Code obfuscation done manual would be tedious and laborious, so there are many tools that can automate it. There are also online tools that automate the process. Despite the availability of many different methods of obfuscation, malicious actors and professional devs often make their own in order to complicate the process of de-obfuscation.

## Running Java Script code
One way to test JavaScript code is to take it to an interpreter like:  [jsconsole](https://jsconsole.com/) 
We could test something like 
`console.log('This is test JavaScript');`
In running this, it would simply print the text "This is test JavaScript" using the console.log function.

## Minifying JavaScript Code
A common method of reducing the readability of a snippet of JavaScript code while keeping it fully functional is JavaScript minification. **Code Minification** means having the entire code  in a single (often very long) line. **Code minification** is useful for longer code, as if our code only consisted of a single line, it would not look much different when minified.
It's a simple concept: *"Take a multiple line code block and condense the entire thing into one line, no hiding anything, just moving lines of code up into one singular line."*
There are some tools that can automate this, like [javascript-minifier](https://javascript-minifier.com/). Where we simple copy and paste the code into and point and click the button to minify.
![[js_minify_1.jpg]]
Once it's minified, try de-obfuscating at [jsconsole](https://jsconsole.com/), it's very simple.

## Packing JavaScript Code 
Another method of obfuscating code is by packing it. Which is another method of using a tool to obfuscate. We can use the [BeautifyTools](http://beautifytools.com/javascript-obfuscator.php) to automate this. It's quite simple, with the use of tools and by understanding the process of how the lines of code can be obfuscated using multiple methods, we can get different more blurred outputs of obfuscation.
![[js_deobf_obfuscator.jpg]]
Code: javascript

```javascript
eval(function(p,a,c,k,e,d){e=function(c){return c};if(!''.replace(/^/,String)){while(c--){d[c]=k[c]||c}k=[function(e){return d[e]}];e=function(){return'\\w+'};c=1};while(c--){if(k[c]){p=p.replace(new RegExp('\\b'+e(c)+'\\b','g'),k[c])}}return p}('5.4(\'3 2 1 0\');',6,6,'Module|Deobfuscation|JavaScript|HTB|log|console'.split('|'),0,{}))
```

We see that our code became much more obfuscated and difficult to read. We can copy this code into [https://jsconsole.com](https://jsconsole.com), to verify that it still does its main function:

![Console output showing obfuscated JavaScript code and version 2.1.2.](https://cdn.services-k8s.prod.aws.htb.systems/content/modules/41/js_deobf_jsconsole_3_1.jpg)

We see that we get the same output.

Note: The above type of obfuscation is known as "packing", which is usually recognizable from the six function arguments used in the initial function "function(p,a,c,k,e,d)".

A `packer` obfuscation tool usually attempts to convert all words and symbols of the code into a list or a dictionary and then refer to them using the `(p,a,c,k,e,d)` function to re-build the original code during execution. The `(p,a,c,k,e,d)` can be different from one packer to another. However, it usually contains a certain order in which the words and symbols of the original code were packed to know how to order them during execution.

While a packer does a great job reducing the code's readability, we can still see its main strings written in cleartext, which may reveal some of its functionality. This is why we may want to look for better ways to obfuscate our code.