---
author: HackTheBoxAcademy
---
Sometimes we need to intercept the HTTP responses from the server before they reach the browser. This can be useful when we want to change how a specific web page looks, like enabling certain disabled fields or showing certain hidden fields, which may help us in our pen testing activities.

Some fields will only allow us to use specific values, like alphanumeric or just numeric, If we intercept that response before it reaches our browser, we can possibly edit it to accept any value, which would enable us to input the payload we used last time directly.

# Burp 
In burp we can enable response interception by going to (**Proxy>Options**) and enabling **Intercept Response** under **Intercept Server Responses:** 

![[response_interception_enable.jpg]]

We can then refresh the page with [**CTRL+SHIFT+R**] in our browser (to force a full refresh).
We would then see the intercepted request and we can click on **forward**. Once we forward the request, we'll see our interception.

![[response_intercept_response_1_1.jpg]]
Changing the **type="number"** on line 27 to **type="text"**, which should enable us to write any value we want. We will also change the **maxlength="3"** to **maxlength="100"** so we can enter longer input:
**Code: html**
```html
<input type="text" id="ip" name="ip" min="1" max="255" maxlength="100"
    oninput="javascript: if (this.value.length > this.maxLength) this.value = this.value.slice(0, this.maxLength);"
    required>
```
Once we click forward, it we can examine if the change worked.

# ZAP
With zap this is done automatically, by clicking step instead of continue.
Remember that step allows to go right to the next step of the communication with the server, intercepting the response.

	However, ZAP HUD also has another powerful feature that can help us in cases like this. While in many instances we may need to intercept the response to make custom changes, if all we wanted was to enable disabled input fields or show hidden input fields, then we can click on the third button on the left (the light bulb icon), and it will enable/show these fields without us having to intercept the response or refresh the page.

*For example, the below web application has the `IP` input field as disabled:*
![[ZAP_disabled_field.jpg]]
We can similarly use that feature to show all hidden fields or buttons. **Burp** also has a similar feature, which we can enable under **Proxy>Options>Response Modification**, then select the options, like **Unhide hidden form fields.**

There also is the feature called the **Comments** button, which indicates the positions where there are HTML comments that are usually only visible in the source code We can click on the **+** button on the left pane and select **Comments** to add the **Comments** button, and once we click on it the **Comments** indicators should be shown. 
For example, the below screenshot shows an indicator position that has a comment, and hovering over it with our cursor shows the comments content:

Being able to modify how the web page looks makes it much easier for us to perform web application penetration testing in certain scenarios instead of having to send our input through an intercepted request. Next, we will see how we can automate this process to modify our changes in the response automatically so we don't have to keep intercepting and manually changing the responses.