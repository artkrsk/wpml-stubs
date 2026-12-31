# WPML Stubs

PHPStan stubs for WPML Multilingual CMS for local development.

## Requirements

- PHP 8.0 or higher
- PHPStan for static analysis

## Dependencies

This package depends on `php-stubs/woocommerce-stubs` to provide `WP_Background_Process` classes that WPML extends. This prevents duplicate class definitions when using both WPML and WooCommerce.

## Installation

```bash
composer require --dev arts/wpml-stubs
```

## Usage with PHPStan

Add to your `phpstan.neon`:

```yaml
parameters:
    scanFiles:
        - vendor/php-stubs/wordpress-stubs/wordpress-stubs.php
        - vendor/arts/wpml-stubs/wpml-stubs.php
```

Use `scanFiles`, not `bootstrapFiles`: PHPStan runs bootstrap files as PHP, and some WPML classes extend Elementor and WooCommerce classes that aren't loaded.

Then run PHPStan with a rule level and more memory than PHP's default 128 MB:

```bash
vendor/bin/phpstan analyse src --level=5 --memory-limit=1G
```

## Generating Stubs

1. Copy `.env.example` to `.env`
2. Set `WPML_PATH` to your WPML installation
3. Run: `composer generate`

```bash
cp .env.example .env
# Edit .env with your path
composer generate
```

## Testing

Run tests to validate generated stubs:

```bash
composer test
```

## License

GPL-3.0-or-later
