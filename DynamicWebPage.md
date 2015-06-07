## Get webapplate

Read [get webapplate](https://github.com/webapplate/webapplate#get-webapplate) to download latest version of webapplate.

## Setup

Read [setup webapplate](https://github.com/webapplate/webapplate#setup) to install essential development tools.

You could change server port or debug stat in `config.js`.

**Change `isDynamic` property to true in `config.js`**. So `server.js` file will enable dynamic webpage features.

## Development

Then, you could run `node server.js` command to start the dynamic web server. Open your browser and type `http://localhost:8000` in URL bar, you will see the welcome page.

![Imgur](http://i.imgur.com/omcQSNg.png)

Now you can follow [express](http://www.expressjs.com/) documentation to do any dynamic web development.

webapplate pre-integrate the [Django-like template - swig](http://paularmstrong.github.io/swig/docs/) syntax to render templates from /views folder. You could change to other template in `server.js`.

The static files are located in `/public` folder and could be accessed via `http://localhost:8000/public` url.
You could check related file structure and use some of these features on your project:
* [Dynamic webapp related structure](https://github.com/webapplate/webapplate/wiki/Structure#8-dynamic-webapp-server-side-support)
* [Static webapp related structure](https://github.com/webapplate/webapplate/wiki/Structure#1-static-webapp-client-side-support) 
* [Multiple language support](https://github.com/webapplate/webapplate/wiki/Structure#4-multiple-language-support-framework)
* [Test](https://github.com/webapplate/webapplate/wiki/Structure#5-test-framework)
* [Quality and style check](https://github.com/webapplate/webapplate/wiki/Structure#6-quality-and-style-check-lint)

## Deployment

Read [dynamic hosting](https://github.com/webapplate/webapplate/wiki/Deployment#1-dynamic-hosting) for host your dynamic web page.

## More

Want to deploy your dynamic web app to Firefox OS marketplace? check [[HostedWebapp]].
