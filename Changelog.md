### 3.4.0 In development


### 3.3.0 2015/12/29

Feature:
* update libaries in jsfiddle to same webapplate version
* use helmet for better server security

Change:
* update gulp-useref with gulp-if
* replace css-minify to nano

Project maintainance:
* update packages

### 3.2.0 2015/11/8

Feature:
* run with babel 6 with es2015 & stage 2 (draft) polyfills
* use postcss + postcss-cssnext instead of cssnext 
* pipe with npm commands
* support editorconfig

Project maintainance:
* update documents

### 3.1.0 2015/11/7

Feature:
* add babel polyfill in karma test
* use document.js instead of jsdoc

Project maintainance:
* upgrade to l20n 3.4
* add node 4.2 LTS test on travis, remove node 0.10 test

### 3.0.0 2015/9/16

Feature:

* upgrade to l20n 3.0
* use predefined eslint google style config
* add node 4.0.0 test on travis

Project maintainance:
* update packages
* update documents

### 3.0.0 Alpha 1 2015/7/21

Feature:
* use eslint instead of jshint and jscs linter
* add `gulp github` support to deploy to github

Change:
* remove grunt support
* use plain jsodc instead of gulp-jsdoc

Project maintainance:
* update packages
* update documents
* update travis to container base
* update to new karma test syntax

### 2.5.0 2015/5/12

Feature:

* can use webapplate as working `cordova` template
* add `gulp pack` support
* add `gulp static` support
* add `jscs-jsdoc` lint support
* only copy `.woff` font for vendor library

Change:
* update `fetch` to 1.8.1

Project maintainance:
* update packages
* update dependency badge via [gemnasium](https://gemnasium.com/) (which also track bower dependency)
* replace `gulp-clean` with `gulp-rimraf`

### 2.4.0 2015/4/7

Feature:

* introduce gulp build tools, now support grunt equivalent `gulp lint`, `gulp docs` and `gulp githooks` commands
* add service worker template
* add `fetch` polyfill

Change
* update material design to 0.3 to minify required size

Project maintainance:

* update packages
* update [jsfiddle](http://jsfiddle.net/gasolin/sxjja37j/) with protocol indipendent url
* update README add `used list` section

Foreseeable change:
* appcache and chrome apps support will be deprecated in gulp build. (In 2015, the preferred webby way is service worker + web app manifest(.json), which conflict with current chrome apps format)

### 2.3.0 2015/3

Feature:

* integrate [babel(6to5)](https://github.com/babel/grunt-babel) to enable write with javascript with es6 features.
* integrate [myth](https://github.com/sindresorhus/grunt-myth) to enable write future proved css.
* [jsfiddle playground](http://jsfiddle.net/gasolin/sxjja37j/)
* [ghapplate](https://github.com/webapplate/ghapplate)
* server side ssh support

Change:

* remove travis test on node 0.11
* add travis test on node 0.12 and io.js

Fix:

* fix jshintrc reference and related js errors

### 2.2.0 2015/2

* add `config.xml` so webapplate become a valid cordova template
* rename tasks/ to grunt/
* add travis test on node 0.11
* update packages
* add [localforage](https://github.com/mozilla/localForage) in bower for client side preference store
* Update cordova document:
** [[CordovaWebapp]]
** [[Structure]]

### 2.1.0 2015/1

* use fixed header by default
* add `deviceready` comment code for cordova
* update packages

### 2.0.1 2014/12
* fix grunt dynamic support
* update packages

### 2.0 2014/11

template with Material Design:
* Replace [Material design with Polymer](https://www.polymer-project.org/docs/elements/material.html) to [Bootstrap material design](http://fezvrasta.github.io/bootstrap-material-design/)

Server side support:
* add `config.js` for central config
* integrate dynamic flash message
* separate route urlconf to urls
* add isDynamic to config dynamic/static server

Cordova ouput
* add `grunt cordova` to export optimized `www/` for cordova project.

Output Test
* add `fileExists` check for `static`, `dynamic`, `pack` grunt task

Project maintainance:

* update packages
* add codacy report
* more restrict jscs lint
* add overview diagram

New wiki documents:
* [[GettingStart]]
* [[StaticWebPage]] for general web site
* [[DynamicWebPage]] for server side web site
* [[HostedWebapp]] for Firefox OS
* [[PackagedWebapp]] for Firefox OS and Chrome packaged App
* [[CordovaWebapp]] for Android and iOS and more

### 1.9 2014/10

* fix `dockerfile` support and default for production (not fetch dependent npm package)
* add server /api route
* add [gremlins.js](https://github.com/marmelab/gremlins.js) for stress test

Project maintainance:

* update packages

### 1.8 2014/9

Dynamic Server Improvements:

* update and use web component as default dynamic page ui
* new `grunt dynamic` task to generate deploy ready web page (not optimized) 
* not use bodyparser constructor
* add `dockerfile` support

Misc:
* not copy web component in `grunt pack`, since packaged app does not support web component yet
* Change apple-icon to 60x60 to align [new spec](https://developer.apple.com/library/ios/documentation/AppleApplications/Reference/SafariWebContent/ConfiguringWebApplications/ConfiguringWebApplications.html)
* link 60x60 icon in manifest
* add hint for lint exclude files
* add validateJSDoc support in jscs
* re-enable pass param to configs, now able to access `pkg` in grunt file again

Project maintainance:

* update packages
* remove jscs-jsdoc since part of it is integrated in jscs

### 1.7 2014/9

* use `load-grunt-configs` to define the grunt configuration by task type in `tasks/configs/`
* new `grunt github` task to generate static files and upload to gh-pages
* add css lint support #73
* update public/test/vendor libraries
  * sinon to 1.10.3
  * chai to 1.9.1
  * mocha to 1.21.4

Project maintainance:

* update packages
* server lint fix

### 1.6 2014/8

* Add git pre-commit hook lint check for jshint, jscs, jsonlint, sloc
* Add normalize-css for css cleanup

Deploy improvement
* `grunt pack` also get optimized #67
* add htmlmin in optimization flow #67
* add web component optimization (via vulcanize) in optional optimization flow #60 
* add `build` stage before `dist/` #60 

Dynamic Server improvement
* add `route/` folder for routes
* apply `jshint/jscs` style check to more server code
* add `sloc` for server code

Change:
* add separate `optimize` task for reuse, now both `grunt static` and `grunt pack` get optimized #67 
* add separate `lint` task for reuse.
* add `usemin` support instead of `dom munger` #67 
* turning path to variables `<%= config.src %>`
* remove `plato` dependence to less depend on Java

Project maintainance:
* update packages
* migrate landing page and [Introduction Slide](http://webapplate.github.io/slide.html) to `webapplate.github.io` (was webapplate.github.io/webapplate)

### 1.5 2014/7/29

lint improvement
* add jscs support #40 , with jsdoc format #58
* add sloc (line of code) support #56
* Use `grunt docs` will generate `jsdoc` and `plato` result in `docs/` folder
* add jsonlint support #62

github page deployment
* add `grunt gh-pages` command to deploy `dist/` to github page #66 

Change:
* use app manifest directly for l20n #65 (reverted cause not compatible with chrome app)
* rename default web component `main` to `app-main`

Project maintainance:
* update project files to pass jscs style check
* project **migrate to https://github.com/webapplate/webapplate domain**
* update packages

### 1.4 2014/7

webapp enhancement
* add `f2c` (firefox to chrome), `c2f` grunt command to copy firefox webapp manifest to chrome webapp json and vice versa

Web component support
* add `<app-main>` sample with polymer #54

Change:
* remove `grunt-bower-task` dependency and adopt [stackoverflow](http://stackoverflow.com/questions/14166591/automate-npm-and-bower-install-with-grunt) tip.
* fix jshint:client exclude list, use same settings(.jshintrc and .jshintignore) as gaia project

Project maintainance:
* create [Introduction Slide](http://webapplate.github.io/slide.html) in landing page
* Run travis tests in parallel
* add node 0.11 support (with travis test passed)
* update packages

### 1.3 2014/6

Change:
* use jshint instead of gjslint
* add `grunt karma` auto unit test
* simplify bower.json
* remove localforge, buildingblock dependency (will use web component in the future)

server side support
* add server 404/500 handler
* add [openshift](https://www.openshift.com/) hosting support

Project maintainance:
* update landing page
* add WHY section to explain the purpose of webapplate project
* update packages
* add devDependencies badge

### 1.2 2014/5

Change:
* update express to 4.x
* rename `app.js` to `server.js`
* integrate l20n via bower, now need run `bower install` before use webapplate.

Grunt script
* add `grunt server` command with live watch
* automatically `bower install` via grunt

Project maintainance:
* add [landing page](http://gasolin.github.io/webapplate/)
* add module dependency badge
* update packages

### 1.1 2014/4

Battery Included:
* Include localForage and building-blocks as default bower pacakge
* auto time grunt for visual build report
* add post data support for server

Fix:
* use specific package version
* lint fix

Project maintainance:
* add [static report badge via codeclimate](https://codeclimate.com/github/gasolin/webapplate)
* remove node 0.8 support and test in travis

### 1.0 2014/1

Enhance JS code quality: 
* support generate jsdoc with `grunt docs` command
* support jslint syntax check with `grunt docs` command
* wrap js to avoid global var pollution
* fix jslint errors

Update test vendor libraries:
* mocha: 1.15.1
* chai: 1.8.1 
* sinon: 1.7.3
* blanket: 1.1.5

Documents
* improve README statements and usage guide.

Restructure Gruntfile
* auto load tasks
* add welcome task

Multiple Locale
* show page after localized

### 0.9 2013/12

Chrome App support
* support chrome browser [Add webapp to Homescreen] (https://developers.google.com/chrome/mobile/docs/installtohomescreen)
* apple webapp compatible

Multiple Locale
* integrate [l20n.js](http://l20n.org/) for `multi-locales` support

Fix
* fix swig template support

Documents
* update [[Structure]] doc to reflect chrome apps and multi locale support

### 0.8, 2013/8

Structure
* change tests to follow gaia test's _test.js conventions
* fix default template links

Bower changes
* register to bower, can use `bower install webapplate` to get webapplate
* rename `component.json` to `bower.json`
* setup `.bowerrc` to get libs into `public/vendor` folder

Misc
* update test vendors: update sinon to 1.7.1
* support squash generated js/css by dom manipulator with `grunt static` command

### 0.7 , 2013/5

Structure
* update app_installer script, can update .webapp when changed version
* fix default js codes by gjslint
* pump referenced jquery to 2.0.0

Enhanced appcache support
* disable appcache by default
* add appcache offline fallback page, learned from [Firefox-OS-Boilerplate-App](https://github.com/robnyman/Firefox-OS-Boilerplate-App)
* add [[Appcache]] configuration doc
* update [[Structure]] to reflect the change

Support server-side mocha test
* add [[TestFramework]] doc
* change default task to use server mocha test
* update travis ci to run all grunt commands

Support server-side coverage
* add grunt:coverage command and export coverage.html
* integrate and add coveralls.io badge on project page

Support complexity report
* Support complexity report via [plato](https://github.com/jsoverson/plato)
* add Complexity report section in [[TestFramework]] doc

### 0.6 , 2013/5/13

Structure
* use static page (root path is `/publish`) by default

Packaged webapp support
* support `grunt pack` command to generate packaged webapp
* able to install packaged webapp locally via test server
* improve [[Deployment]] doc and add `packaged app` section
* update [[Syntax]] doc to add `packaged` app related section

Enhanced Automation
* support `grunt static` command to generate static web page from `/public` folder
* support `grunt clean` command to clean `dist` folder
* add [blanket](http://blanketjs.org/) integration for test coverage in browser
* update test vendors: mocha 1.9.0, chai 1.6.0, sinon 1.7.1

Documents
* add [[Dynamic]] web development doc
* add [[Development]] configurations doc
* separate [[Githubdeployment]], [[AppfogDeployment]], [[HerokuDeployment]] docs
* improve README statements and usage guide.
* move [[ChangeLog]] to separate page

### 0.5 , 2013/5/8

Structure
* change to fit Firefox OS [gaia webapp file structure] (https://github.com/mozilla-b2g/gaia/tree/master/apps), read the [[Structure]] doc for the detail.

Documents
* [[Structure]] doc to explain the overall webapplate structure
* [[Deployment]] doc to explain the deployment steps for production.

Tests Support
* add [mocha](http://visionmedia.github.io/mocha/) as test framework, with [chai](http://chaijs.com/guide/styles/) assertion and [sinon](http://sinonjs.org/docs/) for spies, stubs and mocks.
* integrate client-side commandline mocha test with [mocha-phantomjs](https://github.com/metaskills/mocha-phantomjs) script.
* Run test cases with [Travis CI](https://travis-ci.org/gasolin/webapplate)

### 0.4 , 2013/3

Offline Support
* support appcache generator via [grunt-manifest] (https://npmjs.org/package/grunt-manifest)
* support default `manifest.appcache` template
* patch grunt-manifest to support cachePrefix
* separate `app_installer.js` script for mozApp (Firefox App) install detection

Server Enhancement
* get Grade 'A' in [yslow](http://developer.yahoo.com/yslow/) performance mesurement
  * with default gzip compression support
  * with expire header support

Other boilerplate enhancements
* rename to webapplate
* support favicon and iOS/Android Homescreen Bookmark icon
* step bower and font-awesome back from default until have more graceful integration.
* add `/index.html` for development without server

### 0.3 , 2013/2

* Listen to port 8000
* add static webapp template in `/public`
* add webapp install detection script in `/public/index.html`

### 0.2

* rename to noderea
* support webapp and appcache MIME type
* integrate bower

### 0.1

* init version
* support static and dynamic web app development