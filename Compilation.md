#Test the entire current project app
Before we start compiling, we have to check if everything is working fine.

Once it is done, we can start compiling.

---

#New release version
First, we have to copy all the content available in the `project/` repository in two new repositories named:

* `released/[version number]/full/`
* `released/[version number]/min/`

The `[version number]/` repository makes it easier to keep track of Mado's consecutive release versions. Its nomenclature naturally enables a chronological list of all the release versions.

The `full/` repository keeps the exact copy of Mado's files as they are in the `project/` repository at the time of the compilation. It is preserved unchanged in order to keep a readable code of this version.

The `min/` repository will contain the release version of Mado, as installed by the user.

**Never release a version of Mado from the `project/` repository itself:** the work space and the released product must always be separated.

When it's done, open the Git shell, go to `path/to/mado/released/` and write the Command `grunt` to get your minimized file `mado.js`.

If you want to check or change compilation's running, open `released/Gruntfile.js`.

---

#Compress the code
##Compress the JavaScript
###Google Analytics
We have to remove the `//` for this code in the new mado.js to get the stats running:
```javascript
if (navigator.onLine)
        initStats();
```

###Google Closure Compiler
Use [Google Closure Compiler](http://closure-compiler.appspot.com/home) to compress the JavaScript.

Use `@externs_url` to forbid the Chrome and jQuery functions renaming.

Example:
```javascript
// ==ClosureCompiler==
// @compilation_level ADVANCED_OPTIMIZATIONS
// @externs_url http://closure-compiler.googlecode.com/git/contrib/externs/chrome_extensions.js
// @externs_url http://closure-compiler.googlecode.com/git/contrib/externs/google_analytics_api.js
// @externs_url http://closure-compiler.googlecode.com/git/contrib/externs/jquery-1.9.js
// ==/ClosureCompiler==
yourCode();
```

###Compress the JS files for "More"
All the pages are linked to `more-close-button.js`, but because of this construction we cannot use it as an independant library when it's compilated. So we have to create new JS files with all the JS for each More section and compile it. E.g. `settings.js` in `min` = `more-close-button.js` + `settings.js` + `settings-onload.js` in `full`.

##Compress the CSS
[YUI Compressor Online](http://ganquan.info/yui/) compresses CSS well.

##Compress the HTML
With Chrome, open this HTML page: `released/rm-html_coms.html`. Then, paste your HTML code in the first text area and click the "remove comments" button to get your uncommented HTML code.

Don't forget to replace the JS `<script>` reference tags with this single line:

```javascript
<script type="text/javascript" src="js/mado.js"></script>
```

**Never delete the `script` reference tags in the "Generic JS" section!** This is very important, those files won't be minified, so Mado won't work if you don't reference them anymore.

##Code finalization
###Merge the lines
Before adding the property message, we have to merge the code in each file to a single line. Select the code and type `Ctrl + J` in Sublime Text to do the trick.

###Add the property message
This message has to be added in every single HTML/CSS/JS file written by A+A (and only these files) to be on the first and the second line:

```
/* Property of A+A (juridically known as Allan Rope and Armand Grillet). ALL RIGHTS RESERVED.
See our Terms of Service in the "About" section for further information. */
```

####Specific messages
Specific message for `icons.css`:

```
/* Property of A+A (juridically known as Allan Rope and Armand Grillet). ALL RIGHTS RESERVED.
See our Terms of Service in the "About" section for further information.
Generated via IcoMoon (http://icomoon.io/app/). */
```

Specific message for `reset.css`:

```
/* http://meyerweb.com/eric/tools/css/reset/
   v2.0 | 20110126
   License: none (public domain)
*/
```

---

#Test the entire compiled app
After checking everything on Mado, we have to test it as a "new user". To do that:

1. Close Mado.
1. Open the Chrome developer tools and write `chrome.storage.local.clear();` in the console.
1. Launch Mado and check if everything is working.