Appcache is useful tools

Read

* http://alistapart.com/article/application-cache-is-a-douchebag
* http://appcachefacts.info/

for detail.

To enable appcache support in webapplate, replace html tag in `/public/index.html` from

    <html lang="en">

to

    <html lang="en" manifest="manifest.appcache">

And try to autogenerate appcache from command line

    $ grunt

