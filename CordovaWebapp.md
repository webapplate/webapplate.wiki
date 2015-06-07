[Cordova](http://cordova.apache.org/) app could be deploy to supported platform. Webapplate does not help you create the new cordova project, but it generate optimized `www/` folder for cordova use.

## Get webapplate

Read [get webapplate](https://github.com/webapplate/webapplate#get-webapplate) to download latest version of webapplate.

## Setup

Read [setup webapplate](https://github.com/webapplate/webapplate#setup) to install essential development tools. Then use `public` as your project root folder. Note **you don't have to** use cordova command to generate a template first, webapplate is the cordova template. 

## Development

Follow [cordova guide](http://cordova.apache.org/docs/en/5.0.0/guide_platforms_android_index.md.html#Android%20Platform%20Guide) to add target platform to the project.

ex: to add android as cordova support platform, run command
```
$ cordova platform add android
````

You could run `node server.js` to check current development stat.

Then you could check related file structure and use some of these features on your project:
* [Static webapp related structure](https://github.com/webapplate/webapplate/wiki/Structure#1-static-webapp-client-side-support) 
* [Multiple language support](https://github.com/webapplate/webapplate/wiki/Structure#4-multiple-language-support-framework)
* [Test](https://github.com/webapplate/webapplate/wiki/Structure#5-test-framework)
* [Quality and style check](https://github.com/webapplate/webapplate/wiki/Structure#6-quality-and-style-check-lint)

## Deployment

You could config cordova project in `config.xml` file.
Run `gulp cordova` to generate cordova webapp to `www/` folder.

Once you have `www/` folder, you could run `cordova info` command to check the project information.

## Sign releases with Cordova Android

You need [keystore file](http://developer.android.com/tools/publishing/app-signing.html#signapp) for Android production apk. Create an ant.properties file in platforms/android/ with a keystore path and alias name:

```
key.store=/path/to/keystore/release_key_name.keystore
key.alias=alias_name
```

Then run command

```
$ cordova build android --release
```

Refer to http://ilee.co.uk/Sign-Releases-with-Cordova-Android/
