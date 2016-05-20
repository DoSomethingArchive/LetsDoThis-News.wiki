## Posts
We use WordPress Posts to model our News stories. [[All Posts](https://live-ltd-news.pantheon.io/wp-admin/edit.php)]

* Be sure to select a Category in the right sidebar, and that "Uncategorized" is NOT checked

* We only display content within the "More Fields" section
    * That means anything in the large Visual / WYSWIYG editor is ignored
    * The News Post image is set by the Photo field. We don't use the "Featured Image" which appears in the sidebar. 
    * If you've updated the photo, the updated image may not appear for up to 6 minutes because of caching. A quick way to reset the cache is by navigating to [Pods Admin > Settings](http://live-ltd-news.pantheonsite.io/wp-admin/admin.php?page=pods-settings) and clearing the cache: [(screenshot)](https://cloud.githubusercontent.com/assets/1236811/13970024/732c3a06-f043-11e5-8929-fc5d63953cf6.png)



## Categories
We use WordPress Categories to model our Cause taxonomy vocabulary. [[Edit Categories](https://live-ltd-news.pantheon.io/wp-admin/edit-tags.php?taxonomy=category)]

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