## packaged webapp, static hosting, or dynamic hosting

# 1. Packaged WebApp

Run command 

    $ grunt pack

to run auto test, generate appcache file, and packed the packaged app in `dist/` folder. You'll get `update.webapp` and `application.zip` file.

You can upload those files to [Firefox Marketplace](https://marketplace.firefox.com/).

# 2. Static hosting

Besides packaged app, you can use any server to host static pages for webapplate inherit website. Here are some options for reference.

## 2.1 export a static site

You can run command

    $ grunt static

to generate a static website in `dist/` folder. Then you could publish it anywhere.

You can post the path `http://<your domain>/public/manifest.webapp` to [Firefox Marketplace](https://marketplace.firefox.com/).

## 2.2 use the webapplate without export

### before proceed: change .webapp path to /public

Another thing is to modify `/public/manifest.webapp` and replace paths to reflect the path change.

* `/index.html` to `/public/index.html`
* `/manifest.appcache` to `/public/manifest.appcache`
* `/style/icons/icon128.png` to `/public/style/icons/icon128.png`

## 2.2.1 Local host with Node.js

1. install [node.js](http://www.nodejs.org)

2. To fetch dependent packages, enter the webapplate folder and run

        $ npm install

3. To start the server, run

        $ node app.js

Now you can open browser and see the web page at localhost:8000 

It's mainly used in local development. But if you are familiar with server-side skill, you can host the web on your own server with some configuration.


## 2.2.2 Host by Github Static Page

### before proceed: change .webapp path to /public

Another thing is to modify `/public/manifest.webapp` and replace paths to reflect the path change.

* `/index.html` to `/public/index.html`
* `/manifest.appcache` to `/public/manifest.appcache`
* `/style/icons/icon128.png` to `/public/style/icons/icon128.png`

Note that Github is mainly used for opensource project. thus your website code is visible to anyone.

### Setup a new project

1. Go to [http://github.com](http://github.com) and register an account.
2. Create a project by click 'create a new repo' on top right corner next to your nickname.
3. Choose the 'Repository name' then click 'Create repository' button.

### deploy your project

Github use a special 'gh-page' branch to host static page.

1. So edit your webapplate .git/config file, change the default remote to <your-project-name>.git

ex:

    [remote "origin"]
        fetch = +refs/heads/*:refs/remotes/origin/*
        url = https://github.com/<your account>/<your-project-name>.git

2. branch a gh-page branch

    $ git branch gh-page
    $ git checkout gh-page

3. Edit your webapp here and commit your change

4. git push the gh-page branch to github

    $ git push origin gh-page


# Instructions to deploy webapplate website

You can post the path `http://<your account>.github.io/<your project-name>/public/manifest.webapp` to [Firefox Marketplace](https://marketplace.firefox.com/).

----

# 3. Dynamic hosting

To hosted in dynamic web server, you've follow the guide for configure the [[Dynamic]] page.

### before proceed: change .webapp path to /public

Another thing is to modify `/public/manifest.webapp` and replace paths to reflect the path change.

* `/index.html` to `/public/index.html`
* `/manifest.appcache` to `/public/manifest.appcache`
* `/style/icons/icon128.png` to `/public/style/icons/icon128.png`

## 3.1 Host by appfog

### Setup a new project

1. Go to [https://www.appfog.com/](https://www.appfog.com/) and register an account.
2. Create a project by click 'Create App' on top navigation bar.
3. Choose 'Node Express' as application, and select one of the infrastructure (anyone is fine)
4. Choose your project name below the input field of 'Enter a domain', then click 'Create App' button.

### deploy your project

1. install appfog tool:

    $ npm install af

2. login appfog with af. You need enter your email address and appfog password here

    $ af login

3. Enter your webapplate project, use the command to upload your project to appfog

    $ af update <your project name>

Done!

You can past `http://<domain>/public/manifest.webapp` to [Firefox Marketplace](https://marketplace.firefox.com/).

### Reference

You may want to learn more from [appfog Documentation](https://docs.appfog.com/languages/node)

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

