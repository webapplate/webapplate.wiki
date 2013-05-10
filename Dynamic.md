## Enable dynamic web page development

Look into `app.js`

1. change `app.use("/".....` to `app.use("/publish".....`, which will move all static resources into `publish` path.

2. Uncomment `app.get('/',` route. 

Now you can follow [express](http://www.expressjs.com/) documentation to do any dynamic web development.

webapplate use the Django-like template swig syntax to render templates from /views folder.


## change .webapp path to /public

Another thing is to modify `/public/manifest.webapp` and replace paths to reflect the path change.

* `/index.html` to `/public/index.html`
* `/manifest.appcache` to `/public/manifest.appcache`
* `/style/icons/icon128.png` to `/public/style/icons/icon128.png`