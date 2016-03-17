## Editorial

### Links

* [Dashboard](https://live-ltd-news.pantheon.io/wp-admin)
* [Categories](https://live-ltd-news.pantheon.io/wp-admin/edit-tags.php?taxonomy=category) -- Maintain Cause title, description, image, and corresponding Phoenix ID 

### Posts
* We only display content within the "More Fields" section
    * That means anything in the large Visual / WYSWIYG editor is ignored
    * The News Post image is set by the Photo field. We don't use the "Featured Image" which appears in the sidebar.
* Be sure to select a Category in the right sidebar, and that "Uncategorized" is NOT checked


## Plugins
- **JSON API** - Powers our API endpoints
    - We made a core hack to this plugin so that the `get_category_index` returns all categories regardless if any posts exist, changing `get_categories()` to `$wp_categories = get_categories(array('hide_empty' => 0))` (see `e41d2f4028` Feb 1 2016)
- **Let's Do This** - Custom plugin used to modify the formatting our Post and Category objects returned by the JSON API plugin
- **Pods** - Adds custom fields to our Posts.  

