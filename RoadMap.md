Monitored features that want to be land into nodera:
Welcome to suggest features that help webapp developers.

# Short term

 * Learn from Firefox OS Boilerplate App https://github.com/robnyman/Firefox-OS-Boilerplate-App
 * document
   * guide to upload webapp to Heroku, Appfog, or github page
 * add grunt.js task to verify and export minified site folder, to optimize performance
   * htmlmin https://npmjs.org/package/grunt-contrib-htmlmin
   * cssmin https://npmjs.org/package/grunt-contrib-cssmin
   * uglify https://npmjs.org/package/grunt-contrib-uglify , minified
   * zip public/ as packaged app https://npmjs.org/package/grunt-contrib-compress
 * support firefox os packaged app https://developer.mozilla.org/en-US/docs/Apps/Packaged_apps

# Mid term

 * support chrome webapp https://developers.google.com/chrome/apps/docs/developers_guide
 * support chrome packaged app http://developer.chrome.com/apps/about_apps.html
 * support chrome app and ios app installer
   * better app install script refer to https://github.com/JayCanuck/enyo-2-components/blob/master/webappinstaller/WebAppInstaller.js

 * provide template by grunt.js
   * template for easily start with Firefox OS UI Building Block, JQuery Mobile, Bootstrap

 * add grunt.js task to validate works
   * js - contrib-jshint, jslint, jsvalidate, jshint, linter
   * css - contrib-csslint
   * html - html
   * manifest.webapp

 * (?) add grunt.js task to move bower package into public/lib folder
 
# Long term

 * powerful build script refer to https://github.com/h5bp/ant-build-script

# Landed Features

 * integrate grunt.js to provide build script (0.4)
 * add grunt.js task to generate appcache list - manifest (0.4)
 * Learn from HTML5 boilerplate https://github.com/h5bp/mobile-boilerplate (0.4)