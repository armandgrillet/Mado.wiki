##A new version
The first obvious thing is to copy all the content available in `projet` in a new repository `released/[number of version]/full`. 

When it's done open the Git shell, go on `path/to/mado/released` and write the command `grunt` to get your minimized file.
If you want to check or change compilation's running, open `Gruntfile.js` in `released`.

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

##Sublime Text
Type `Ctrl + J` to merge everything in one line.
