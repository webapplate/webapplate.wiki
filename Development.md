There are 2 types of webapp:

* Hosted webapp
* packaged webapp

Hosted webapp is pure website but can act like app.
Inherit from web, there are two kinds of Hosted webapp:

* static hosted webapp
* dynamic hosted webapp

Packaged webapp packed resources for offline use.

## Use Firefox OS Simulator

Definitly you should try to use [Firefox OS Simulator](https://developer.mozilla.org/en-US/docs/Tools/Firefox_OS_Simulator) for early stage development.

The easiest is add `manifest.webapp` into Firefox OS Simulator dashboard. The `manifest.webapp` will be validated and packaged your webapp to run in simulator. And if you connect your device with your desktop. You are able to 'push' your webapp into real device via Firefox OS Simulator to check if your webapp works well.


## Local host webapp with Node.js

You can install webapp via URL as well. First you have to follow these steps to install required packages.

1. install [node.js](http://www.nodejs.org)

2. To fetch dependent packages, enter the webapplate folder and run

        $ npm install

3. To start the server, run

        $ node app.js

Now you can open browser and see the web page at http://localhost:8000/. 

It's mainly used in local development. But if you are familiar with server-side skill, you can host the web on your own server with some configuration.

You can check your desktop's ip address via `ifconfig` or `ipconfig`(windows) command, and type `http://<real ip>:8000/` in device browser to install webapp from local server.


### before proceed: change .webapp path to /public

Another thing is to modify `/public/manifest.webapp` and replace paths to reflect the path change.

* `/index.html` to `/public/index.html`
* `/manifest.appcache` to `/public/manifest.appcache`
* `/style/icons/icon128.png` to `/public/style/icons/icon128.png`

Read [[Dynamic]] doc to enable dynamic web development function if you want to make a dynamic hosted webapp.

----

## Locally install packaged webapp into real device

1. modify app.js

open `app.js`. Change `/publish` to `/dist`, then run:

    $ node app.js

to start the server.

2. You can check your desktop's ip address via `ifconfig` or `ipconfig`(windows) command

3. modify manifest.webapp

modify `manifest.webapp` to remove `appcache_path`, and add 'package_path' with full url like `http://<real ip>:8000/package.zip`

and type `http://<real ip>:8000/install.html` in device browser to install packaged webapp from local server.

4. export packaged webapp

run 

    $ grunt pack

to generate packaged webapp(package.zip), `manifest.webapp`, and `install.html` to `dist/` folder.
