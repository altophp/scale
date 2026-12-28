<h1 align="center">
  <a href="https://altophp.com/scale">
    <img src=".github/alto-scale.svg" alt="ALTO Scale">
  </a>
</h1>

Strict mathematical scales for typography, spacing, grids, and rhythmic design systems.

<p align="center">
  <img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.4%2B-00B7FF?logoColor=00B7FF&amp;labelColor=050608">
  <img alt="CI" src="https://img.shields.io/github/actions/workflow/status/altophp/scale/CI.yml?branch=main&amp;label=Tests&amp;labelColor=050608&amp;color=00B7FF">
  <a href="https://packagist.org/packages/alto/scale"><img alt="Packagist" src="https://img.shields.io/packagist/v/alto/scale?label=Packagist&amp;labelColor=050608&amp;color=00B7FF"></a>
  <img alt="License" src="https://img.shields.io/github/license/altophp/scale?label=License&amp;labelColor=050608&amp;color=00B7FF">
  <a href="https://github.com/sponsors/smnandre"><img alt="GitHub Sponsors" src="https://img.shields.io/github/sponsors/smnandre?logo=githubsponsors&amp;logoColor=00B7FF&amp;label=%20Sponsor&amp;labelColor=050608&amp;color=00B7FF"></a>
</p>

ALTO Scale turns a progression into the values of a design system: type
sizes, spacing, grid steps. It reads modular, linear, Fibonacci, and
multi-strand scales through one API, guesses the scale behind existing
values, and checks a list of values against a scale.

## Installation

```bash
composer require alto/scale
```

ALTO Scale requires PHP 8.4 or later, with no other Composer package.

## Quick Start

```php
<?php

require __DIR__.'/vendor/autoload.php';

use Alto\Scale\Scale;

$type = Scale::majorThird(16);

echo json_encode($type->range(-1, 2)), "\n";
echo $type->snap(19.8), "\n";
```

```text
{"-1":12.8,"0":16,"1":20,"2":25}
20
```

## Documentation

- [Installation](docs/installation.md)
- [Getting started](docs/getting-started.md)
- [Scales](docs/scales.md): modular, linear, Fibonacci, multi-strand
- [Guess a scale](docs/guessing.md)
- [Lint values](docs/linting.md)

## Contributing

Contributions of all kinds are welcome. Visit the
[project on GitHub](https://github.com/altophp/scale) to
[report a bug](https://github.com/altophp/scale/issues/new),
[suggest a feature](https://github.com/altophp/scale/issues/new), or
[open a pull request](https://github.com/altophp/scale/pulls).

Before submitting code, run:

```bash
# Runs PHP CS Fixer, PHPStan, and PHPUnit
composer qa
```

Changes to public behavior should include tests and documentation.

## Support

ALTO Scale is open source and independently maintained by
[Simon André](https://smnandre.dev). If it is useful to your work, you can
support its continued development through
[GitHub Sponsors](https://github.com/sponsors/smnandre).

Sharing the package or
[starring it on GitHub](https://github.com/altophp/scale) also helps.

## License

ALTO Scale is released by [ALTO PHP](https://altophp.com) under the
[MIT License](LICENSE).
