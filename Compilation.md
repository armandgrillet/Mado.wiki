#Test the entire current project app
Before we start compiling, we have to check if everything is working fine.

Once it is done, we can start compiling.

---

#Grunt
Open the Shell, then type `cd path/to/the/builder/repository`.

Type `grunt`.

Your `min` folder is here and all the HTML/CSS is ready for production.

#Compress the JavaScript
##Google Closure Compiler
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

Many functions linked to third-party libraries are fucked up with Closure Compiler, we have to manually debug them. Critical points:
* The properties of `chrome.fileSystem.chooseEntry` like `suggestedName`.
* `marked.setOptions` and the property `gfm` linked to this library.
* `Countable.once`
* `counter.characters` and `counter.words`
* Functions linked to the background page such as `backgroundPage.newBounds(chrome.app.window.current().getBounds());`
* The properties of `chrome.mediaGalleries.getMediaFileSystems` like `interactive`.
* All the functions linked to `service` and `tracker`.

---

#Test the entire compiled app
After checking everything on Mado, we have to test it as a "new user". To do that:

1. Close Mado.
1. Open the Chrome developer tools and write `chrome.storage.local.clear();` in the console.
1. Launch Mado and check if everything is working.