# Composer installation

Open `Terminal` on (Linux or MAC) or `PowerShell` (on Windows) insite the theme our plugin path and run:

```bash
composer require juniorenato/wp-builder
```

At the beginning of the `functions.php` file, if are you using in a theme, or the principal plugin file, insert the following line to import composer dependencies:

```php
// Set composer autoloader
require_once __DIR__ .'/vendor/autoload.php';

// Initialize the builder
new Builder;
```

# Manual Installation

Download the [lastast release](https://github.com/juniorenato/wp-builder/releases/lastest), and extract it to become your project root.