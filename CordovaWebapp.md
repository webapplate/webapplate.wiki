[Cordova](http://cordova.apache.org/) app could be deploy to supported platform. Webapplate does not help you create the new cordova project, but it generate optimized `www/` folder for cordova use.

## Get webapplate

Read [get webapplate](https://github.com/webapplate/webapplate#get-webapplate) to download latest version of webapplate.

## Setup

Read [setup webapplate](https://github.com/webapplate/webapplate#setup) to install essential development tools.

Follow [cordova guide](http://cordova.apache.org/docs/en/4.0.0/guide_platforms_android_index.md.html#Android%20Platform%20Guide) to generate cordova project via command. Then add target platform to the project.

## Development

You could run `grunt server` to check current development stat.

Then you could check related file structure and use some of these features on your project:
* [Static webapp related structure](https://github.com/webapplate/webapplate/wiki/Structure#1-static-webapp-client-side-support) 
* [Multiple language support](https://github.com/webapplate/webapplate/wiki/Structure#4-multiple-language-support-framework)
* [Test](https://github.com/webapplate/webapplate/wiki/Structure#5-test-framework)
* [Quality and style check](https://github.com/webapplate/webapplate/wiki/Structure#6-quality-and-style-check-lint)

## Deployment

run `grunt cordova` to generate cordova webapp to `www/` folder. And copy it to target cordova project.
