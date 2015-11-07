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

This will create a directory "app-name". 'cd' into this directory and set to production mode to save disk quota.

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

### Deploy with `gulp dynamic`

From webapplate there's `gulp dynamic` command which will copy essential contents to `dist` folder.
For openshift we could create a git repository in `dist` folder and upload it to the server.

1. run command

```
npm run dynamic
```

which will copy server.js, package.json, public/, views/, routes/ into `dist` folder.

2. edit `package.json` to remove postinstall attribute.

We assum you have run npm install/bower install locally so the bower packages are located in `public/vendor` folder.

So we'll remove `postinstall` attribute in `package.json`.

3. create openshift git repository

run command:

```
git init
```

to create an empty git repository.

Then add the openshift remote repository via command:

```
git remote add origin ssh://[id]@[app name]-[domain name].rhcloud.com/~/git/[app].git/
```
which is shown in `https://openshift.redhat.com/app/console/application/[id]-[doman name]`.

You are able to get id via web UI or via command:

```
rhc app show [app name] | grep Git
```

4. add rhc remote access

Edit `.git/config` and add following data in it

```
[rhc]
        app-id = [id]
        app-name = [app name]
        domain-name = [domain name]
```

5. push to openshift

Then you could run command to push your site to openshift 

```
git add server.js package.json public/ views/ routes/
git commit -m "init"
git push -f origin master
```

Done!

### Reference

You may want to learn more from [OpenShift Documentation](https://www.openshift.com/developers/documentation)
