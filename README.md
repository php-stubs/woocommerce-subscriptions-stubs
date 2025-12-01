# WooCommerce Subscriptions Stubs

[![Packagist stats](https://img.shields.io/packagist/dt/php-stubs/woocommerce-subscriptions-stubs.svg)](https://packagist.org/packages/php-stubs/woocommerce-subscriptions-stubs/stats)
[![Packagist](https://img.shields.io/packagist/v/php-stubs/woocommerce-subscriptions-stubs.svg?color=4CC61E&style=popout)](https://packagist.org/packages/php-stubs/woocommerce-subscriptions-stubs)
[![Tweet](https://img.shields.io/badge/Tweet-share-d5d5d5?style=social&logo=twitter)](https://twitter.com/intent/tweet?text=https%3A%2F%2Fgithub.com%2Fphp-stubs%2Fwoocommerce-stubs&url=I%20use%20php-stubs%2Fwoocommerce-subscriptions-stubs%20for%20IDE%20completion%20and%20static%20analysis)

This package provides stub declarations for the [WooCommerce Subscriptions plugin](https://woocommerce.com/products/woocommerce-subscriptions/)
functions, classes and interfaces.
These stubs can help plugin and theme developers leverage IDE completion
and static analysis tools like [PHPStan](https://github.com/phpstan/phpstan).

The stubs are generated directly from the source
using [php-stubs/generator](https://github.com/php-stubs/generator).

## Requirements

- PHP >=7.4

## Installation

Require this package as a development dependency with [Composer](https://getcomposer.org).

```bash
composer require --dev php-stubs/woocommerce-subscriptions-stubs
```

Alternatively you may download `woocommerce-subscriptions-stubs.php` directly.

## Usage in PHPStan

Include stubs in PHPStan configuration file.

```yaml
parameters:
    bootstrapFiles:
        - vendor/php-stubs/woocommerce-stubs/woocommerce-stubs.php
        - vendor/php-stubs/woocommerce-subscriptions-stubs/woocommerce-subscriptions-stubs.php
```

## Support package maintenance

Please consider supporting this work.

[![Sponsor](https://github.com/szepeviktor/.github/raw/master/.github/assets/github-like-sponsor-button.svg)](https://github.com/sponsors/php-stubs)

Thank you!
