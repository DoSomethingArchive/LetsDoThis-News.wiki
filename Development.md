We use WordPress hosted on Pantheon to manage our News content and provide the API used by our [iOS](https://github.com/DoSomething/LetsDoThis-iOS) and [Android](https://github.com/DoSomething/LetsDoThis-Android) apps. 


## Plugins
- **Pods** - Adds custom fields to our Posts  
- **JSON API** - Provides API endpoints
    - We made a core hack to this plugin so that the `get_category_index` returns all categories regardless if any posts exist, changing `get_categories()` to `$wp_categories = get_categories(array('hide_empty' => 0))` (see `e41d2f4028` Feb 1 2016)
- **Let's Do This** - Custom plugin to modify Post and Category response objects returned by JSON API endpoints

## Contributing

You'll need to be added to our Pantheon team in order to push changes to our development/production environments.