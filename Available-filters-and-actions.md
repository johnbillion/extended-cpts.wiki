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

### Since

2.4.0

---

## ext-cpts/{$post_type}/names

```php
apply_filters( "ext-cpts/{$post_type}/names", array $names )
```

Filter the plural, singular, and slug names for this post type.

### Parameters

<dl>
<dt>$names</dt>
<dd><em>(array)</em> The plural, singular, and slug names (if any were specified).</dd>
</dl>

### Since

2.4.0

---

## ext-cpts/args

```php
apply_filters( 'ext-cpts/args', array $args, string $post_type )
```

Filter the arguments for a post type.

### Parameters

<dl>
<dt>$args</dt>
<dd><em>(array)</em> The post type arguments.</dd>
<dt>$post_type</dt>
<dd><em>(string)</em> The post type name.</dd>
</dl>

### Since

4.4.1

---

## ext-cpts/names

```php
apply_filters( 'ext-cpts/names', array $names, string $post_type )
```

Filter the plural, singular, and slug names for a post type.

### Parameters

<dl>
<dt>$names</dt>
<dd><em>(array)</em> The plural, singular, and slug names (if any were specified).</dd>
<dt>$post_type</dt>
<dd><em>(string)</em> The post type name.</dd>
</dl>

### Since

4.4.1

---

## ext-cpts/{$post_type}/instance

```php
do_action( "ext-cpts/{$post_type}/instance", \ExtCPTs\PostType $instance )
```

Fired when the extended post type instance is set up.

### Parameters

<dl>
<dt>$instance</dt>
<dd><em>(\ExtCPTs\PostType)</em> The extended post type instance.</dd>
</dl>

### Since

4.0.0

---

## ext-cpts/{$post_type}/admin-instance

```php
do_action( "ext-cpts/{$post_type}/admin-instance", \ExtCPTs\PostTypeAdmin $instance )
```

Fired when the extended post type admin instance is set up.

### Parameters

<dl>
<dt>$instance</dt>
<dd><em>(\ExtCPTs\PostTypeAdmin)</em> The extended post type admin instance.</dd>
</dl>

### Since

5.0.0

---

## ext-taxos/{$taxonomy}/args

```php
apply_filters( "ext-taxos/{$taxonomy}/args", array $args )
```

Filter the arguments for this taxonomy.

### Parameters

<dl>
<dt>$args</dt>
<dd><em>(array)</em> The taxonomy arguments.</dd>
</dl>

### Since

2.0.0

---

## ext-taxos/{$taxonomy}/names

```php
apply_filters( "ext-taxos/{$taxonomy}/names", array $names )
```

Filter the plural, singular, and slug for this taxonomy.

### Parameters

<dl>
<dt>$names</dt>
<dd><em>(array)</em> The plural, singular, and slug names (if any were specified).</dd>
</dl>

### Since

2.0.0

---

## ext-taxos/args

```php
apply_filters( 'ext-taxos/args', array $args, string $post_type )
```

Filter the arguments for a taxonomy.

### Parameters

<dl>
<dt>$args</dt>
<dd><em>(array)</em> The taxonomy arguments.</dd>
<dt>$taxonomy</dt>
<dd><em>(string)</em> The taxonomy name.</dd>
</dl>

### Since

4.4.1

---

## ext-taxos/names

```php
apply_filters( 'ext-taxos/names', array $names, string $post_type )
```

Filter the plural, singular, and slug for a taxonomy.

### Parameters

<dl>
<dt>$names</dt>
<dd><em>(array)</em> The plural, singular, and slug names (if any were specified).</dd>
<dt>$taxonomy</dt>
<dd><em>(string)</em> The taxonomy name.</dd>
</dl>

### Since

4.4.1

---

## ext-taxos/{$taxonomy}/instance

```php
do_action( "ext-taxos/{$taxonomy}/instance", \ExtCPTs\Taxonomy $instance )
```

Fired when the extended taxonomy instance is set up.

### Parameters

<dl>
<dt>$instance</dt>
<dd><em>(\ExtCPTs\Taxonomy)</em> The extended taxonomy instance.</dd>
</dl>

### Since

4.0.0

---

## ext-taxos/{$taxonomy}/admin-instance

```php
do_action( "ext-taxos/{$taxonomy}/admin-instance", \ExtCPTs\TaxonomyAdmin $instance )
```

Fired when the extended taxonomy admin instance is set up.

### Parameters

<dl>
<dt>$instance</dt>
<dd><em>(\ExtCPTs\TaxonomyAdmin)</em> The extended taxonomy admin instance.</dd>
</dl>

### Since

5.0.0
