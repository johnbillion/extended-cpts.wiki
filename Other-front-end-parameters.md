Along with [[Custom permalink structures]], [[Query vars for sorting]], and [[Query vars for filtering]], several other parameters are available that provide functionality for the front end.

## Show in Feed

Posts of this post type can be added to the site's main RSS feed by passing boolean `true` to the `show_in_feed` parameter.

```php
register_extended_post_type( 'article', array(
	'show_in_feed' => true
) );
```