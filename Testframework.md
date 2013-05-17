There are two perspectives to do the test.

# 1 Test conventions

You can choose to follow the rules based on your development type (on browser or server-side):

* files need to be named with `test_` prefix
* (browser test compatibility) make sure include the `test_` file and the target file for test in `public/test/html`
* (server-side test compatibility) make sure you add this section in each test file:

    if ('undefined' != typeof require) {
      // Require server-side-specific modules
      var chai = require('chai');
      var assert = chai.assert;
    }

Thus can fetch required resource in server-side.

# 2. Browser test

## 2.1 with browser

Drag and drop public/test/unittest/index.html into browser, and see the test report.

## 2.2 with command line

Run command 

    $ grunt mocha_phantomjs

To do the auto browser unit tests.

The client side unit test will be triggered while running `grunt pack` or `grunt static` command.

# 3. Server-side test

The server side unit test will be triggered while running default grunt command.
Type

    $ grunt

or

    $ grunt mochacov

To do the auto server-side unit test.

