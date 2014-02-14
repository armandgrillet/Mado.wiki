##A new release
The first obvious thing is to copy all the content available in `project` in a new repository `released/[number of version]/full`. 

When it's done open the Git shell, go on `path/to/mado/released` and write the Command `grunt` to get your minimized file `mado.js`.
If you want to check or change compilation's running, open `released/Gruntfile.js`.

##JavaScript
###Google Analytics
We have to remove the `\\` for this code in the new mado.js to get the stats running:
```javascript
if (navigator.onLine)
        initStats();
```

###Google Closure Compiler
To compile the JavaScript we use [Google Closure Compiler](http://closure-compiler.appspot.com/home).
We need to use @externs_url to forbid the renaming of Chrome and jQuery functions.

Example:
```javascript
// ==ClosureCompiler==
// @compilation_level ADVANCED_OPTIMIZATIONS
// @externs_url http://closure-compiler.googlecode.com/git/contrib/externs/chrome_extensions.js
// @externs_url http://closure-compiler.googlecode.com/git/contrib/externs/jquery-1.9.js
// ==/ClosureCompiler==
yourCode();
```

##CSS
[This Website](http://ganquan.info/yui/) compiles CSS well.

##HTML
You can find an HTML page openable with Chrome in `released/rm-html_coms.html` to quickly remove the comments.

##Add the copyright and merge the lines
###Merge the lines
Before adding the property message, we have to merge the code in one line. Select the code and type `Ctrl + J` in Sublime Text to do the trick.

###Property
This message has to be added in every single HTML/CSS/JS file written by A+A to be on the first and the second line:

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

##Check one more thing
After checking everything on Mado, we have to test it as a "new user". To do that:
1. Close Mado.
1. Go on the background page and write `chrome.storage.local.clear();` in the console.
1. Launch Mado and check if everything is working.