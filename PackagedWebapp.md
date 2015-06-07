Packaged webapp are supported both on Firefox and Chrome browser. Packaged webapp could be opened and act as stand alone app.

## Get webapplate

Read [get webapplate](https://github.com/webapplate/webapplate#get-webapplate) to download latest version of webapplate.

## Setup

Read [setup webapplate](https://github.com/webapplate/webapplate#setup) to install essential development tools.

## Development

You could run `node server.js` to check current development stat.

Drag `/public/index.html` into browser. Or select `/public/manifest.webapp` in [Firefox WebIDE](https://developer.mozilla.org/en-US/docs/Tools/WebIDE) or Chrome Extension page.

webapplate enable you to genergate the packaged web app via command:

```
$ gulp pack
```

Which will try to optimize the source for faster web app.

**Here are the additional files that turn web page to web app**
* [Firefox webapp manifest](https://github.com/webapplate/webapplate/wiki/Structure#21-firefox-webapp-support)
* [Chrome webapp manifest](https://github.com/webapplate/webapplate/wiki/Structure#22-chrome-apps-support)

Then you could check related file structure and use some of these features on your project:
* [Static webapp related structure](https://github.com/webapplate/webapplate/wiki/Structure#1-static-webapp-client-side-support) 
* [Multiple language support](https://github.com/webapplate/webapplate/wiki/Structure#4-multiple-language-support-framework)
* [Test](https://github.com/webapplate/webapplate/wiki/Structure#5-test-framework)
* [Quality and style check](https://github.com/webapplate/webapplate/wiki/Structure#6-quality-and-style-check-lint)

## Deployment

To only install required library for production, run

        $ npm install --production

run `grunt pack` to generate packaged webapp. Check [packaged webapp deployment](https://github.com/webapplate/webapplate/wiki/Deployment#3-packaged-webapp) for more detail.
