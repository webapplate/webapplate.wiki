[Appfog](https://www.appfog.com/) support plenty of languages, including node.js.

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
