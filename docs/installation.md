# Installation

ALTO Scale needs PHP 8.4 or later, with no extension and no other Composer
package.

## Requirements

- PHP 8.4 or later.

## Install the package

```bash
composer require alto/scale
```

## Verify

```bash
composer show alto/scale
```

Then read one step of a scale:

```php
use Alto\Scale\Scale;

echo Scale::linear(base: 0, increment: 8)->get(3);
```

```text
24
```

When this works, continue with [Getting started](getting-started.md).
