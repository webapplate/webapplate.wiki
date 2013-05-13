## packaged webapp, static hosting, or dynamic hosting

# 1. Packaged WebApp

Run command 

    $ grunt pack

to run auto test, generate appcache file, and packed the packaged app in `dist/` folder. You'll get `manifest.webapp` and `package.zip` file.

You can upload `package.zip` file to [Firefox Marketplace](https://marketplace.firefox.com/).

Note the packaged app should follow [Content Security Policy](https://developer.mozilla.org/en-US/docs/Security/CSP/Default_CSP_restrictions) (CSP) rules.

Read [[Development]] if you want to install packaged webapp locally.

----

# 2. Static hosting

Besides packaged app, you can use any server to host static pages for webapplate inherit website. Here are some options for reference.

## 2.1 export a static site

You can run command

    $ grunt static

to generate a static website in `dist/` folder. Then you could publish it anywhere.

Once the site is deployed, you can post the path `http://<your domain>/public/manifest.webapp` to [Firefox Marketplace](https://marketplace.firefox.com/).

## 2.2 use the webapplate without export

### before proceed: change .webapp path to /public

Another thing is to modify `/public/manifest.webapp` and replace paths to reflect the path change.

* `/index.html` to `/public/index.html`
* `/manifest.appcache` to `/public/manifest.appcache`
* `/style/icons/icon128.png` to `/public/style/icons/icon128.png`

## Host by Github Static Page

Read [[GithubDeployment]] for detail.

----

# 3. Dynamic hosting

To hosted in dynamic web server, you've follow the guide for configure the [[Dynamic]] page.

### before proceed: change .webapp path to /public

Another thing is to modify `/public/manifest.webapp` and replace paths to reflect the path change.

* `/index.html` to `/public/index.html`
* `/manifest.appcache` to `/public/manifest.appcache`
* `/style/icons/icon128.png` to `/public/style/icons/icon128.png`

## 3.1 Host by appfog

Read [[AppfogDeployment]] for detail.

## 3.2 Host by Heroku

### Setup a new project

1. Go to [https://www.heroku.com/](https://www.heroku.com/) and register an account.
2. Create a project by click 'Create a new app' on the bottom of dashboard.
3. Choose your project name

### deploy your project

1. clone the default project source from heroku

    $ git clone git@heroku.com:<your project name>.git -o heroku

2. replace content to yours
3. git push the repository to heroku

    $ git push

Done!

You can past `http://<domain>/public/manifest.webapp` to [Firefox Marketplace](https://marketplace.firefox.com/).

### Reference

You may want to learn more from [Heroku Documentation](https://devcenter.heroku.com/)

