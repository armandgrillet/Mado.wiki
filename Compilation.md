##A new release
The first obvious thing is to copy all the content available in `projet` in a new repository `released/[number of version]/full`. 

When it's done open the Git shell, go on `path/to/mado/released` and write the command `grunt` to get your minimized file `mado.js`.
If you want to check or change compilation's running, open `released/Gruntfile.js`.

##JavaScript
###Google Analytics
We have to remove the `\\` for this code (in the onload.js part) to get the stats again:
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
This website compiles well the CSS : [here](http://ganquan.info/yui/).

##HTML
A HTML page openable with Chrome is on the projet (`released/rm-html_coms.html`) to remove the comments quickly.

##Add the copyright and merge the lines
###Property
This message has to be added in every HTML/CSS/JS files written by A+A to be on the first and the second line:

```
Property of A+A (juridically known as Allan Rope and Armand Grillet). ALL RIGHTS RESERVED.
See our Terms of Service in the "About" section for further information. 
```

The last thing to do is to merge the code (except the property message) in one line, select the code and type `Ctrl + J` in Sublime Text to do the trick.

##Check one more thing
After checking everything on Mado, the last thing is to be "a new user". To do that:
* Close Mado.
* Go on the background page and write `chrome.storage.local.clear();` in the console. 
* Launch Mado and check if everything is working. 