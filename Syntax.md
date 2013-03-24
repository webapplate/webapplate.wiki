You can refter to [HTML5 mobile boilerplate] (https://github.com/h5bp/mobile-boilerplate/wiki) for more comprehensive mobile app support

# The Markup

## SEO

    <title></title>
    <meta name="description" content="">

The meta tag with a name description is used in search engine results. They will be rendered as text to describe this page when the site is listed.

## Mobile screen

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

This is more widely supported by modern smartphones, including but not limited to: iOS, Android, Palm Pre, Blackberry, Windows Phone 7.

## IE compatible

    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">

Force IE run in latest mode.

## Debugger

    <!-- Debugger - remove for production -->
    <script src="https://getfirebug.com/firebug-lite.js"></script>

Firebug lite serves as the debugging tool that can be installed on any browser by including the script in a web page.

## Google Analytics

    <script>
        var _gaq=[["_setAccount","UA-XXXXX-X"],["_trackPageview"]];
        (function(d,t){var g=d.createElement(t),s=d.getElementsByTagName(t)[0];g.async=1;
        g.src=("https:"==location.protocol?"//ssl":"//www")+".google-analytics.com/ga.js";
        s.parentNode.insertBefore(g,s)}(document,"script"));
    </script>

Add Google Analytics tracking code into your web page

# The resource

## favicon.ico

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