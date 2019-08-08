Extended CPTs provides a mechanism for registering public query vars which allow users to filter your post type archives by various fields. This also works in `WP_Query`, although the main advantage is the fact these are _public_ query vars accessible via URL parameters.

Think of these as the front-end equivalent of list table filters in the admin area, minus the UI.

The array keys in the `site_filters` array are used as the names of the query vars, which is `my_foo` and `my_genre` in the example below. Be careful with query var name clashes!

## Example

```php
register_extended_post_type( 'article', array(

	'site_filters' => array(
		'my_foo' => array(
			'meta_key' => 'foo'
		),
		'my_genre' => array(
			'taxonomy' => 'genre'
		),
	),

) );
```

This allows your post type archive to be filtered thusly:

`example.com/articles/?my_foo=bar`

It also allows you to filter posts in `WP_Query` thusly:

```php
new WP_Query( array(
	'post_type' => 'article',
	'my_foo'    => 'bar',
) );
```

## Available filter types

### Post Meta Field Value

Allow posts to be filtered by an exact match on the value of the given meta key by using the `meta_key` parameter:

```php
'my_foo' => array(
	'meta_key' => 'foo',
),
```

You can additionally specify a `meta_query` parameter if your query var needs to provide a complex meta query filter, rather than just a match on the value. For example:

```php
'my_foo' => array(
	'meta_key'   => 'foo',
	'meta_query' => array(
		'compare' => '>',
		'type'    => 'NUMERIC',
	),
),
```

### Post Meta Field Search

Allow posts to be filtered by a search on the value of the given meta key by using the `meta_search_key` parameter. Uses a `LIKE '%{value}%'` query in SQL.

```php
'my_foo' => array(
	'meta_search_key' => 'foo',
),
```

The `meta_query` parameter documented above is also supported.

### Post Meta Field Exists

Allow posts to be filtered by posts which contain a meta field with the given meta key and a non-empty value, by using the `meta_exists` parameter. This performs a `NOT IN ( '', '0', 'false', 'null' )` query for the meta value.

```php
'complete' => array(
	'meta_exists' => 'complete'
),
```

### Post Meta Key Exists

Allow posts to be filtered by posts which contain a meta field with the given meta key, regardless of its value, by using the `meta_key_exists` parameter. This performs an `EXISTS` query for the meta key.

```php
'help_needed' => array(
	'meta_key_exists' => 'help_needed'
),
```

### Taxonomy Terms

Allow posts to be filtered by their taxonomy terms by using the `taxonomy` parameter. Note that this is just a wrapper for WordPress' built-in taxonomy term filtering, because posts can be filtered by their taxonomy terms by default. Watch out for query var name clashes!

```php
'my_genre' => array(
	'taxonomy' => 'genre',
),
```

## Restricting Access to Filters by User Capability

Any filter can be restricted so it's only available to users with a given capability by using the `cap` parameter:

```php
'my_filter' => array(
	'meta_key' => 'foo',
	'cap'      => 'manage_options',
),
```