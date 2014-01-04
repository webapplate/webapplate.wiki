Monitored features that want to be land into webapplate:
Welcome to suggest features that help webapp developers.

# Short term

  * unittest build-in scripts
  * examples & guides
  * improve updating page with https://github.com/julienw/self-updating-packaged-app
  * better app install script refer to https://github.com/JayCanuck/enyo-2-components/blob/master/webappinstaller/WebAppInstaller.js

# Mid term

  * Generator: provide template by grunt.js
    * template for easily start with Firefox OS UI Building Block, JQuery Mobile, Bootstrap..

 * Provide more client side helpers
   * webpayment integration, refer to https://github.com/Jaxo/fxosstub , https://developer.mozilla.org/en-US/docs/Web/Apps/Publishing/In-app_payments?redirectlocale=en-US&redirectslug=Apps%2FPublishing%2FIn-app_payments
   * persona integration
   * open badge integration
   * Google Wallet digital goods

 * add grunt.js task to validate works
   * css - contrib-csslint
   * html - html
   * manifest.webapp

 * to optimize performance
   * htmlmin https://npmjs.org/package/grunt-contrib-htmlmin

  * page.js http://visionmedia.github.io/page.js/ for client side route (?)

# Long term

  * powerful build script refer to https://github.com/h5bp/ant-build-script

  * Chrome app Support
    * support chrome webapp https://developers.google.com/chrome/apps/docs/developers_guide
    * support chrome app and ios app installer

# Landed Features

  * add grunt.js task to validate js works - jslint (1.0)
  * support chrome packaged app http://developer.chrome.com/apps/about_apps.html (0.9)
  * add grunt.js task to move bower package into public/vendor folder (0.8)
  * cssmin https://npmjs.org/package/grunt-contrib-cssmin  (0.8)
  * uglify https://npmjs.org/package/grunt-contrib-uglify , minified  (0.8)
  * server-side blanket test coverage (0.8)
  * server-side mocha test (0.7)
  * support firefox os packaged app https://developer.mozilla.org/en-US/docs/Apps/Packaged_apps (0.6)
  * add guide to upload webapp to Heroku, Appfog, or github page (0.5)
  * integrate grunt.js to provide build script (0.4)
  * add grunt.js task to generate appcache list - manifest (0.4)
  * Learn from HTML5 boilerplate https://github.com/h5bp/mobile-boilerplate (0.4)