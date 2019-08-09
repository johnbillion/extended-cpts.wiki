This page lists changes made in recent versions of Extended CPTs that are of interest to developers, for example new arguments and other new features. For a complete changelog, see [the Releases page](https://github.com/johnbillion/extended-cpts/releases).

## 4.2.6 - 2018-09-08

It's now possible to specify a `default` argument in a filter, so posts are filtered by that value by default. Example:

```php
'admin_filters' => array(
	'colour' => array(
		'meta_key' => 'colour',
		'default'  => 'red',
	),
),
```

A `meta_key_exists` filter type has been introduced, which performs a real `EXISTS` query on the meta key rather than the truthy meta value query that the `meta_exists` filter performs. Example:

```php
'help_needed' => array(
	'meta_key_exists' => array(
		'help_needed' => 'Help Needed',
	),
),
```