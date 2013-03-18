Nodera use [express](http://www.expressjs.com) for server and [swig](http://paularmstrong.github.com/swig) for template.

The Controller sample is (in app.js):

    app.get('/', function(req, res) {
        res.render('index.html', {foo:'bar'});
    });

TBD