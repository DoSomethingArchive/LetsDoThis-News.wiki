We use WordPress hosted on Pantheon to manage our News content and provide the API used by our [iOS](https://github.com/DoSomething/LetsDoThis-iOS) and [Android](https://github.com/DoSomething/LetsDoThis-Android) apps. 


## Contributed plugins

### Pods
https://wordpress.org/plugins/json-api/

Adds custom fields to our Posts.

 
### JSON API
https://wordpress.org/plugins/json-api/

Provides [DS News API endpoints](https://github.com/DoSomething/LetsDoThis-News/wiki/API).

**NOTE** We made a core hack to this plugin so that the `get_category_index` returns all categories regardless if any posts exist, changing `get_categories()` to `$wp_categories = get_categories(array('hide_empty' => 0))` (see `e41d2f4028` Feb 1 2016)

## Custom plugins

###Let's Do This
https://github.com/DoSomething/LetsDoThis-News/tree/master/wp-content/plugins/letsdothis

Custom plugin to modify Post and Category response objects returned by JSON API plugin.

## Contributing

You'll need to be added to our Pantheon team in order to push changes to our development/production environments.

We keep this repo as a [clone of the hosted Pantheon repository](https://pantheon.io/docs/guides/collaborative-development/#git-repositories-on-pantheon) for documentation, to open up issues and pull requests.

* Clone repository from Pantheon site to setup the project locally. 
    * I've had pretty good luck using [Kalabox](http://www.kalabox.io/), which supports Pantheon environments: add your Pantheon credentials and it gives a UI to select a Pantheon site and spin it up locally. It's been a little easier than MAMP or setting up locally on Mac PHP

* Add this `Github LetsDoThis-News` repository [as a remote](https://pantheon.io/docs/guides/collaborative-development/#synchronizing-existing-pantheon-sites-to-github). 
````
$ git remote add github git@github.com:DoSomething/LetsDoThis-News.git
$ git remote -v
````

* Create a new branch to test work locally, and push the branch to your `github` remote. Open a [pull request](https://github.com/DoSomething/LetsDoThis-News/pulls?q=is%3Apr+is%3Aclosed) against `master` in Github for code review (and to close out any issues if applicable)

* Upon merge to `master`, you'll need to update your local `master` and push your new changes to the Pantheon `master`. Pushing to `master` on Pantheon will magically deploy the changes to our development environment.

````
git pull github master
git push origin master
````

* Code is deployed to our test and production environments via the web Pantheon admin UI. 
