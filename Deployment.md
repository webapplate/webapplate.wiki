# Instructions to deploy webapplate website

# Dynamic hosting

## appfog

### Setup a new project

1. Go to [https://www.appfog.com/](https://www.appfog.com/) and register an account.
2. Create a project by click 'Create App' on top navigation bar.
3. Choose 'Node Express' as application, and select one of the infrastructure (anyone is fine)
4. Choose your project name below the input field of 'Enter a domain', then click 'Create App' button.

### deploy your project

1. install appfog tool:

    # npm install af

2. login appfog with af. You need enter your email address and appfog password here

    $ af login

3. Enter your webapplate project, use the command to upload your project to appfog

    $ af update <your project name>

Done!

### Reference

You may want to learn more from [appfog Documentation](https://docs.appfog.com/languages/node)

## Heroku

### Setup a new project

1. Go to [https://www.heroku.com/](https://www.heroku.com/) and register an account.
2. Create a project by click 'Create a new app' on the bottom of dashboard.
3. Choose your project name

### deploy your project

1. git clone git@heroku.com:<your project name>.git -o heroku
2. replace content to yours
3. git push

Done!

### Reference

You may want to learn more from [Heroku Documentation](https://devcenter.heroku.com/)

# Static hosting

## Github Page

### Setup a new project

1. Go to [http://github.com](http://github.com) and register an account.
2. Create a project by click 'create a new repo' on top right corner next to your nickname.
3. Choose the 'Repository name' then click 'Create repository' button.



