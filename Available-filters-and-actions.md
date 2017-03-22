## ext-cpts/{$post_type}/args

```php
apply_filters( "ext-cpts/{$post_type}/args", array $args )
```

Filter the arguments for this post type.

### Parameters

<dl>
<dt>$args</dt>
<dd><em>(array)</em> The post type arguments.</dd>
</dl>

---

## ext-cpts/{$post_type}/names

```php
apply_filters( "ext-cpts/{$post_type}/names", array $names )
```

Filter the names for this post type.

### Parameters

<dl>
<dt>$names</dt>
<dd><em>(array)</em> The plural, singular, and slug names (if any were specified).</dd>
</dl>

---

## ext-cpts/{$post_type}/instance

```php
do_action( "ext-cpts/{$post_type}/instance", Extended_CPT $instance )
```

Fired when the extended post type instance is set up.

### Parameters

<dl>
<dt>$instance</dt>
<dd><em>(Extended_CPT)</em> The extended post type instance.</dd>
</dl>