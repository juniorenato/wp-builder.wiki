Let's create a basic Custom Post Type, Taxonomy and admin page.

# Custom Post Types

For complete guide, access the [Post Types documentation](https://github.com/juniorenato/wp-builder/blob/master/lib/PostTypes/README.md).

```php
use WPB\PostTypes\CustomPostType;

// Create a custom post type
(new CustomPostType)->register('company', 'company', 'companies');
```

# Taxonomies

For complete guide, access the [Taxonomiesw complete documentation](https://github.com/juniorenato/wp-builder/blob/master/lib/Taxonomies/README.md).

```php
use WPB\Taxonomies\Taxonomy;

// Create a taxonomy
(new Taxonomy)->register('country', 'company', 'country', 'countries');
```

# Pages

For complete guide, access the [Pages documentation](https://github.com/juniorenato/wp-builder/tree/master/lib/Pages/README.md).

```php
use WPB\Pages\AdminPage;

// Create a Admin Page
(new AdminPage)->register('theme options', function() {
    echo '<h1>Hello World!</h1>';
});
```