Hosted webapp has no difference between static/dynamic web pages. But it only add the manifest file to address several app-like features. Currently only Firefox OS and desktop Firefox browser support hosted webapp.

## Get webapplate

Read [get webapplate](https://github.com/webapplate/webapplate#get-webapplate) to download latest version of webapplate.

## Setup

Read [setup webapplate](https://github.com/webapplate/webapplate#setup) to install essential development tools.

You could change server port or debug stat in `config.js`.

## Development

To start the server, run

    ```
    $ grunt server
    ```

    or call the `server.js` manually.

    ```
    $ node server.js
    ```

with `grunt server` command, the browser and server will auto reload when you edit any js file within webapplate so you could preview the result directly.

To the project, run

```
$ grunt
```

For server side web app, or

```
$ grunt test
```

For client side web app.

**Here are the additional files that turn web page to web app**
* [Firefox webapp manifest](https://github.com/webapplate/webapplate/wiki/Structure#21-firefox-webapp-support)

Then you could check related file structure and use some of these features on your project:
* [Dynamic webapp related structure](https://github.com/webapplate/webapplate/wiki/Structure#8-dynamic-webapp-server-side-support)
* [Static webapp related structure](https://github.com/webapplate/webapplate/wiki/Structure#1-static-webapp-client-side-support) 
* [Multiple language support](https://github.com/webapplate/webapplate/wiki/Structure#4-multiple-language-support-framework)
* [Test](https://github.com/webapplate/webapplate/wiki/Structure#5-test-framework)
* [Quality and style check](https://github.com/webapplate/webapplate/wiki/Structure#6-quality-and-style-check-lint)

## Deployment

To only install required library for production, run

```
$ npm install --production
```

Read [static hosting](https://github.com/webapplate/webapplate/wiki/Deployment#2-static-hosting) or [dynamic hosting](https://github.com/webapplate/webapplate/wiki/Deployment#1-dynamic-hosting) for host your web app. You could put hosted webapp onto [Marketplace](http://marketplace.firefox.com/) and download via Firefox OS or desktop Firefox browser.

