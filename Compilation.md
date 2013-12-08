## JavaScript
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

## CSS