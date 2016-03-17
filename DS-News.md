The DS News API and CMS is powered by WordPress.

## Plugins
- **JSON API** - Powers our API endpoints
    - We made a core hack to this plugin so that the `get_category_index` returns all categories regardless if any posts exist, changing `get_categories()` to `$wp_categories = get_categories(array('hide_empty' => 0))` (see `e41d2f4028` Feb 1 2016)
- **Let's Do This** - Custom plugin to modify Post and Category response objects returned by JSON API endpoints
- **Pods** - Adds custom fields to our Posts.  


## Editorial

### Posts
We use WordPress Posts to model our News stories. [[All Posts](https://live-ltd-news.pantheon.io/wp-admin/edit.php)]

* We only display content within the "More Fields" section
    * That means anything in the large Visual / WYSWIYG editor is ignored
    * The News Post image is set by the Photo field. We don't use the "Featured Image" which appears in the sidebar.

* Be sure to select a Category in the right sidebar, and that "Uncategorized" is NOT checked

### Categories
We use WordPress Categories to model our Cause taxonomy vocabulary. [[Edit Categories](https://live-ltd-news.pantheon.io/wp-admin/edit-tags.php?taxonomy=category)]

Do not edit these unless you know what you're doing.

Public facing fields:
* Title
* Description - Appears on the Cause Detail
* Hex - 6 character hexadecimal value, displayed on the Cause List
* Image - Appears on Cause Detail

Private but important fields:
* Phoenix Term ID - used to load the relevant Campaigns from Phoenix API

Unused:
* Slug
* Parent