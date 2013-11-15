## Enable dynamic web page development

Look into `app.js`

1. change `app.use("/".....` to `app.use("/publish".....`, which will move all static resources into `publish` path.

2. Uncomment `app.get('/',` route. 

Now you can follow [express](http://www.expressjs.com/) documentation to do any dynamic web development.

webapplate use the [Django-like template - swig](http://paularmstrong.github.io/swig/docs/) syntax to render templates from /views folder.
