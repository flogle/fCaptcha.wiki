# How to use
## Link the code
You will need to link the code to your website by adding this code with a Github file _(Recommended)_ after you have download [fCaptcha.js](https://github.com/flogle/fCaptcha/blob/master/fCaptcha.js) and [fCaptcha.css](https://github.com/flogle/fCaptcha/blob/master/fCaptcha.css) and [jQuery](https://jquery.com/)

```HTML
<link rel="stylesheet" href="fCaptcha.css">
<script src="fCaptcha.js"></script>
<script src="jquery-3.6.1.min.js"></script>
<script src="index.js"></script>
```
## How use the code
After you have linked the files needed you will have to add this code in your HTML where you want your fCaptcha to be.The class of the div can be anything you want.
```HTML
<div class="fCaptcha"></div>
```
In the JavaScript you will run this code when you want the fCaptcha to show.
```JavaScript
textfCaptcha(".fCaptcha", () => {
 // Do stuff on verification of not being a bot
}, null, null, null, false, "Enter the text you see to go to the test page")
```
The params for the function textfCaptcha are:
* **(Required)** A Selector for the HTML element to add the fCaptcha in to.
* **(Required)** A function that will run when the user confirms that they are not a bot
* _(Optional can be null)_ A function that will run when the user presses that verify button even if it is incorrect
* _(Optional can be null)_ A function that will run when the user changes the fCaptcha
* _(Optional can be null)_ A function that will run when the user gets the verification incorrect
* _(Optional can not be null)_ caseSensitive: By default it is true when set to false the verification can be lower as long as the input is the same as the verification text
* _(Optional can be null)_ message: By default the message is `Enter the text you see` but you can change it to any message you want to display
* _(Optional can not be null)_ pos: By default it is `left` you can change it to `left`, `right`, `center` and `justify` it will change the position of the fCaptcha to the input pos