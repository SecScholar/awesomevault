Most websites use **JavaScript** to perform their functions, even though **HTML** is used to determine the websites main fields and parameters, and **CSS** is used to design the user interface. **JavaScript** is used to perform functions necessary to run the website in the background and invisible to the user/consumer.

Despite source code being available at the client-side, our browsers render it, this way we don't pay attention to the HTML source code. 
*However, us bug bounty hunters and web app testers are required to review source code.*

In most web browsers it's easy to view source code. There usually is a hot-key to quickly access it from the keyboard or you can right click to view alternative viewing options, and see an option for viewing page source.

*In a web pages source code, we will see many different types of codes, and they can all be defined as elements within the HTML code or outside of .*
Here is an example. 
![[js_deobf_mainsite_source_1.jpg]]
## CSS

*`CSS` code is either defined `internally` within the same `HTML` file between `<style>` elements, or defined `externally` in a separate `.css` file and referenced within the `HTML` code.*

In this case, we see that the `CSS` is internally defined, as seen in the code snippet below:

Code: html

```html
    <style>
        *,
        html {
            margin: 0;
            padding: 0;
            border: 0;
        }
        ...SNIP...
        h1 {
            font-size: 144px;
        }
        p {
            font-size: 64px;
        }
    </style>
```

*If a page `CSS` style is externally defined, the external `.css` file is referred to with the `<link>` tag within the HTML head, as follows:*

Code: html

```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

---

## JavaScript

*The same concept applies to `JavaScript`. It can be internally written between `<script>` elements or written into a separate `.js` file and referenced within the `HTML` code.*

We can see in our `HTML` source that the `.js` file is referenced externally:

Code: html

```html
<script src="secret.js"></script>
```

We can check out the script by clicking on `secret.js`, which should take us directly into the script. When we visit it, we see that the code is very complicated and cannot be comprehended:

Code: javascript

```javascript

eval(function (p, a, c, k, e, d) { e = function (c) { '...SNIP... |true|function'.split('|'), 0, {}))
```

The reason behind this is `code obfuscation`. What is it? How is it done? Where is it used?