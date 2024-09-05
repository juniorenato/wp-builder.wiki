First of all, you need to know the [register_post_type](https://developer.wordpress.org/reference/functions/register_post_type/) function in the native WordPress library.

Knowing this, let's get started.

# Creating a new custom post type

For a basic configuration, you only need three fields `post_type_name`, `singular_name`, `plural_name`.

Let's start with a post type called **Product** and the `post_type_name` called `cpt_product`:

## Fast mode

```php
use WPB\PostTypes\CustomPostType;

// Create a custom post type
new CustomPostType('company', 'company', 'companies');
```

## Detailed mode

```php
use WPB\PostType\PostType;

$postType = new CustomPostType

// Set post type key
$postType->setPostType('cpt_product');

// Set post type labels (sungular, plural)
$postType->setLabels('product', 'products');

// Register the new custom post type
$postType->register();
```

# Edit Post Type

## Change default labels

The CPTs have many labels for different areas of the dashboard and website, to modify the default settings you can use the `labels` method.

In WordPress documentation you can know [all labels possibility](https://developer.wordpress.org/reference/functions/get_post_type_labels/).

```php
// You can use a associative array
$postType->labels([
    'menu_name' => 'Products',
    'add_new' => 'Add new product',
]);

// Or for a unique change use two parameters (key and value):
$postType->labels('menu_name', 'Products');
$postType->labels('add_new', 'Add new product');
```

## Change default args

As in `labels` adding arguments can be done with the `args` method, one by one or several at once:

```php
// You can use a array with kay -> value
$args = [
    'show_in_rest' => true,
    'rest_base' => 'product',
];
$postType->addArgs($args);

// Or for a unique change use two parameters (key and value):
$postType->addArgs('show_in_rest', true);
$postType->addArgs('rest_base', 'product');
```

# Aditional helper methods

The `CustomPostType` class has helper methods:

```php
// Change menu icon
$postType->icon('dashicons-admin-links');

// Set the menu position
$postType->position(20);
```
