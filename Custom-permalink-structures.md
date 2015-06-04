Custom post types registered with WordPress' `register_post_type()` function don't allow for a custom permalink structure, unless you want to dive into the Rewrite API and pull your hair out in the process.

Extended CPTs allows a custom permalink structure to be specified via the `permastruct` parameter in the `rewrite` argument.

## Examples

```php
register_extended_post_type( 'article', array(

	'rewrite' => array(
		'permastruct' => '/foo/%custom_tax%/%article%/%post_id%'
	),

) );
```

```php
register_extended_post_type( 'article', array(

	'rewrite' => array(
		'permastruct' => '/articles/%year%/%monthnum%/%article%'
	),

) );
```

All of [WordPress' built-in rewrite tags](https://codex.wordpress.org/Using_Permalinks#Structure_Tags) are supported, including dates and custom taxonomies. The exception is that you must use the post type name as a rewrite tag instead of `%postname%`, which is `%article%` in the above example.

## Rewrite Rule Testing

Extended CPTs automatically integrates with the [Rewrite Rule Testing plugin](https://wordpress.org/plugins/rewrite-testing/) by programatically generating a suite of test permalinks according to your specified permastruct. Sweet, eh?