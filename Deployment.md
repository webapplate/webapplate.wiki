## packaged webapp, static hosting, or dynamic hosting


# 1. Dynamic hosting

To hosted web in service provider, You don't need to change any settings before deploy your website.

Basically you could hosting your webapplate project with any host provider with node support. Here's [a list of hosting providers](https://github.com/joyent/node/wiki/node-hosting
). We also test some providers and provide instructions below.

## 1.1 Host by OpenShift

Read [[OpenShiftDeployment]] for detail.

## 1.2 Host by Heroku

Read [[HerokuDeployment]] for detail.

## 1.3 Host by appfog

Read [[AppfogDeployment]] for detail.

## 1.4 Enable dynamic web page support

If you need dynamic web page support, you can follow the guide to enable the [[Dynamic]] page capability with [express](http://expressjs.com/).


----

# 2. Static hosting

Besides packaged app, you can use any server to host static pages for webapplate inherit website. Here are some options for reference.

## 2.1 export a static site

You can run command

    $ npm run static

to generate a static website in `dist/` folder. Then you could publish it anywhere.

Once the site is deployed, you can post the path `http://<your domain>/public/manifest.webapp` to [Firefox Marketplace](https://marketplace.firefox.com/).

## 2.2 use the webapplate without export

### before proceed: change .webapp path to /public

Another thing is to modify `/public/manifest.webapp` and replace paths to reflect the path change.

* `/index.html` to `/public/index.html`
* `/manifest.appcache` to `/public/manifest.appcache`
* `/style/icons/icon128.png` to `/public/style/icons/icon128.png`

## 2.2.1 Host by Github Static Page

Read [[GithubDeployment]] for detail.

----

# 3. Packaged WebApp

Run command 

    $ npm run pack

to run auto test, generate appcache file, and packed the packaged app in `dist/` folder. You'll get `manifest.webapp` and `package.zip` file.

You can upload `package.zip` file to [Firefox Marketplace](https://marketplace.firefox.com/).

Note the packaged app should follow [Content Security Policy](https://developer.mozilla.org/en-US/docs/Security/CSP/Default_CSP_restrictions) (CSP) rules.

Read [[Development]] if you want to install packaged webapp locally.
