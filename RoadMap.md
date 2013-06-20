Monitored features that want to be land into webapplate:
Welcome to suggest features that help webapp developers.

# Short term

  * unittest build-in scripts
  * examples & guides
    * Port Firefox OS Boilerplate to webapplate https://github.com/robnyman/Firefox-OS-Boilerplate-App
    * migrate Firefox OS UI Demos to webapplate

  * improve updating page with https://github.com/julienw/self-updating-packaged-app

  * Generator: provide template by grunt.js
    * template for easily start with Firefox OS UI Building Block, JQuery Mobile, Bootstrap

  * page.js http://visionmedia.github.io/page.js/ for client side route (?)

# Mid term

Support Mozilla projects
  * webpayment integration, refer to https://github.com/Jaxo/fxosstub , https://developer.mozilla.org/en-US/docs/Web/Apps/Publishing/In-app_payments?redirectlocale=en-US&redirectslug=Apps%2FPublishing%2FIn-app_payments
  * persona integration
  * open badge integration

  * (?) add grunt.js task to move bower package into public/lib folder

 * add grunt.js task to validate works
   * js - contrib-jshint, jslint, jsvalidate, jshint, linter
   * css - contrib-csslint
   * html - html
   * manifest.webapp

 * to optimize performance
   * htmlmin https://npmjs.org/package/grunt-contrib-htmlmin
   * cssmin https://npmjs.org/package/grunt-contrib-cssmin
   * uglify https://npmjs.org/package/grunt-contrib-uglify , minified

# Long term

  * powerful build script refer to https://github.com/h5bp/ant-build-script

Support Chrome app
  * support chrome webapp https://developers.google.com/chrome/apps/docs/developers_guide
  * support chrome packaged app http://developer.chrome.com/apps/about_apps.html
  * support chrome app and ios app installer
    * better app install script refer to https://github.com/JayCanuck/enyo-2-components/blob/master/webappinstaller/WebAppInstaller.js

# Landed Features

  * cssmin https://npmjs.org/package/grunt-contrib-cssmin  (0.8)
  * uglify https://npmjs.org/package/grunt-contrib-uglify , minified  (0.8)
  * server-side blanket test coverage (0.8)
  * server-side mocha test (0.7)
  * support firefox os packaged app https://developer.mozilla.org/en-US/docs/Apps/Packaged_apps (0.6)
  * add guide to upload webapp to Heroku, Appfog, or github page (0.5)
  * integrate grunt.js to provide build script (0.4)
  * add grunt.js task to generate appcache list - manifest (0.4)
  * Learn from HTML5 boilerplate https://github.com/h5bp/mobile-boilerplate (0.4)