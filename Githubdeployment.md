Note that Github is mainly used for opensource project. thus your website code is visible to anyone.

Github page hosting reference is here [https://help.github.com/articles/user-organization-and-project-pages](https://help.github.com/articles/user-organization-and-project-pages)

### Short cut

From `1.5` webapplate support `grunt gh-pages` command.

So you could run

```
$ grunt static
$ grunt gh-pages
```

To generate the optimized static web pages and deploy to github page.


The below is the manual instructions.
Check `deploy your project` section if you don't know how to change from webapplte to your project git repo.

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

```
    $ git branch gh-page
    $ git checkout gh-page
```

3. Edit your webapp here and commit your change

4. git push the gh-page branch to github

    $ git push origin gh-page

You can post the path `http://<your account>.github.io/<your project-name>/public/manifest.webapp` to [Firefox Marketplace](https://marketplace.firefox.com/).
