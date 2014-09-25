1. *HTML5 Mobile Web App support in mind*: Mobile friendly templates based on [Mobile Boilerplate](https://github.com/h5bp/mobile-boilerplate), MIME types, favicons and webapp manifest (Firefox OS).

2. WebApp ready: provide every elements that needs to apply your webapp to [Firefox Marketplace](http://marketplace.firefox.com/), and provide `Firefox webapp install detection script` for self hosting. 
  * Support add WebApp to Homescreen from Chrome and Saffari mobile.
  * Also provide the manifest file for Chrome App to [Chrome Store](https://chrome.google.com/webstore).

3. Dynamic Server-side support based on [express](http://www.expressjs.com): Provide `grade A` speed web server/client configuration in [yslow](http://developer.yahoo.com/yslow/) measurement.

4. Support `offline appcache` and `packaged webapp` generator via [grunt.js](https://github.com/gunta/grunt-manifest) that make `offline webapp` support easier.

5. Support client side localization for webapp via [l20n](https://github.com/l20n/l20n.js/blob/master/docs/html.md)

6. Per commit style checking for js, css, json via [jshint](http://www.jshint.com/), [jscs](https://github.com/mdevils/node-jscs), [csslint](https://github.com/stubbornella/csslint), [jsonlint](https://www.npmjs.org/package/grunt-jsonlint).

7. Integrate unittest with browser via [karma](http://karma-runner.github.io/0.12/index.html) test runner and [mocha](http://visionmedia.github.io/mocha/) JS test framework
