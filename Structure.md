# The structure

    webapplate /
     ├── index.html
     ├── package.json
     ├── app.js
     ├── views
     │   ├── index.html
     │   └── main.html
     ├── public
     │   ├── index.html
     │   └── carrier_power_off.png
     ├── Gruntfile.js
     └── component.json

# package.json

# Server side support

### app.js

The server script written by node.js and express, which provide grade 'A' speed web server configuration in [yslow](http://developer.yahoo.com/yslow/) measurement.

Use command :

    node app.js

to start the server with default port 8000.

browse

    http://localhost:8000

will bring you to /index.html

# index.html

Use the Django-like template [swig](http://paularmstrong.github.com/swig) syntax to render templates from /views folder. You can change the template support in app.js

## /view

Server side templates are defined here.

# index.html

# /public: Static web support

### favicon.ico

Browser always fetch 16x16 favicon.ico.
You can convert a favicon.ico by http://www.favicon.cc

You can link ico somewhere.

    <link rel="icon" href="/public/favicon.ico"  type="image/x-icon" />
    <!--[if IE]><link rel="shortcut icon" href="/public/favicon.ico"  type="image/x-icon" /><![endif]-->

## apple-touch-icon-precomposed.png

Android and iOS device use this image as desktop bookmark.

You can link to the icon from the header of your website, which allows you to custom name the icon image, as well as put it in in any directory you like.

    <link rel="apple-touch-icon-precomposed" href="/public/apple-touch-icon-precomposed.png" /> 

serve a 57x57 png will let Android and iOS device have nice looking bookmark of your site.


     <link rel="apple-touch-icon" href="/public/apple-touch-icon-precomposed.png" />  

with this link iPhone will add glossy effect on these icon and show on screen.


# The manifest

Currently webapp Manifest is only supported from firefox https://developer.mozilla.org/en-US/docs/Apps/Manifest

# The GruntFile

GruntFile.js current used for appcache generator. You can refer the syntax from [Grunt Manifest] (https://npmjs.org/package/grunt-manifest)