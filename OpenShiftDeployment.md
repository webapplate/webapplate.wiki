[OpenShift](https://www.openshift.com) support plenty of languages, including node.js.

### Setup a new project

1. Go to [https://www.openshift.com](https://www.openshift.com) and register an account.
2. install tools [https://www.openshift.com/get-started](https://www.openshift.com/get-started)
3. setup the environment and enter a namespace

### deploy your project

1. install OpenShift tool:
```
    $ sudo gem install rhc
```
2. login OpenShift Online with rhc. You need enter your email address and OpenShift password here
```
    $ rhc setup
```
3. create first application via
```
    $ rhc create-app <app name> nodejs-0.10
```

This will create a directory <app-name>. 'cd' into this directory and set to production mode to save disk quota.

```
rhc env set NPM_CONFIG_PRODUCTION="true"
```

4. edit `package.json` for bower install path

Change "postinstall" property to following value:

```
"postinstall": "HOME=$HOME/app-root/runtime bower install"
```

5. Copy webapplate into project, use the command to upload your project to OpenShift

```
    $ git commit -a -m "My change"
    $ git push
```

Done!

You can past `http://<domain>/public/manifest.webapp` to [Firefox Marketplace](https://marketplace.firefox.com/).

### Reference

You may want to learn more from [OpenShift Documentation](https://www.openshift.com/developers/documentation)
