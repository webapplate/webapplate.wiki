# The structure

Webapplate denotes "webapp template". Provide templates that suit for both offline and server hosting webapp development.

The structure:

    webapplate /
     ├── app.js
     ├── views
     │   ├── index.html
     │   └── main.html
     ├── package.json
     ├── Gruntfile.js
     └── component.json
     │
     ├── index.html
     └── public
         ├── index.html
         ├── manifest.webapp 
         ├── js 
         ├── style
         └── test

# Server side support

## app.js

The server script written by node.js and express, which provide grade 'A' speed web server configuration in [yslow](http://developer.yahoo.com/yslow/) measurement.

Use command :

    node app.js

to start the server with default port 8000.

browse

    http://localhost:8000

will bring you to /index.html

app.js also define the controller of server side web pages.

## /view

Server side templates are defined here.

Default templates use the Django-like template [swig](http://paularmstrong.github.com/swig) syntax. You can change the template support in app.js.

### index.html

It inherit template from main.html.
The default setting will redirect page to /public/index.html. Comment the 'meta' tag can stop the redirection.

### main.html

define basic syntax of dynamic page.

## package.json

Inherit the node package modules ([npm](https://npmjs.org/)) tool.

To fetch dependent packages, enter the webapplate folder and run

    $ npm install

## Gruntfile.js

GruntFile.js current used for appcache generator. You can refer the syntax from [Grunt Manifest] (https://npmjs.org/package/grunt-manifest)

Currently Gruntfile has appcache support. You can define the rule to generate appcache here.

To generate appcache, run

    $ grunt

the manifest.appcache will be generated at public/manifest.appcache

## components.json

[bower](http://sindresorhus.com/bower-components/) use components.json to manage Javascript libraries.

To manage libraries, config component.json and run

    $ bower install

bower will fetch proper libraries to components/ folder, which will be hosted as /public/lib folder.

# Static web support

## /public

The structure follows Firefox OS [gaia file structure](https://github.com/mozilla-b2g/gaia/tree/master/apps).


### manifest.json

Currently webapp Manifest is only supported from firefox https://developer.mozilla.org/en-US/docs/Apps/Manifest

### index.html

Here is the build-in Template [[Syntax]] Explanation.

### /public/style/icons/favicon.ico

Browser always fetch 16x16 favicon.ico.
You can convert a favicon.ico by http://www.favicon.cc

You can link ico somewhere.

    <link rel="icon" href="/public/favicon.ico"  type="image/x-icon" />
    <!--[if IE]><link rel="shortcut icon" href="/public/favicon.ico"  type="image/x-icon" /><![endif]-->

### /public/style/icons/apple-touch-icon-precomposed.png

Android and iOS device use this image as desktop bookmark.

You can link to the icon from the header of your website, which allows you to custom name the icon image, as well as put it in in any directory you like.

    <link rel="apple-touch-icon-precomposed" href="/public/apple-touch-icon-precomposed.png" /> 

serve a 57x57 png will let Android and iOS device have nice looking bookmark of your site.

     <link rel="apple-touch-icon" href="/public/apple-touch-icon-precomposed.png" />  

with this link iPhone will add glossy effect on these icon and show on screen.
